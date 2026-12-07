# Neptune IAM Authentication: Cutover Plan and Development Team Tasks

## Summary

The infrastructure for Neptune IAM authentication is ready. The one remaining blocker is application code: **custom apps on EKS must sign their Neptune requests with SigV4 before IAM auth can be switched on.**

- **DevOps (done):** IAM policies, EC2 instance profile, EKS node role permissions, and a SigV4 signing proxy on the admin EC2 server for developer and admin access. Tested end to end.
- **Development team (open):** add SigV4 signing to each custom application that connects to Neptune, verify it against the cluster, and confirm readiness.
- **Joint (last step):** a coordinated change to enable IAM database authentication on the Neptune cluster.

The design deliberately avoids IRSA, an in-cluster signing proxy, and sidecar signing. The reasons are set out under *Why this design*.

## Why the cutover needs coordination

Neptune's IAM setting is a single cluster-wide switch with no grace period. The moment it is enabled, Neptune rejects every connection that is not signed with AWS Signature Version 4 (SigV4).

That means every client must be able to sign **before** the switch is flipped, or it loses access immediately:

| Client | How it reaches Neptune | Signing status |
| --- | --- | --- |
| Custom apps on EKS | Direct from pods, HTTPS and WebSocket | **Needs app code change (dev team)** |
| Developer workstations | SSH tunnel through the admin EC2 server | Ready: signed by the proxy on the admin server |
| Admin tools and data-loading scripts on the admin EC2 | Local connection on the admin server | Ready: signed by the proxy on the admin server |

Once the EKS apps sign their requests, the cluster can be switched with no downtime.

EKS apps sign their own requests with node-role credentials. People and admin scripts go through the single proxy on the admin server, which signs with the instance profile.

## Completed by DevOps

All infrastructure prerequisites are in place and tested.

**IAM**

- Created the Neptune data-access IAM policies.
- Attached an IAM instance profile containing the data-access policy to the admin EC2 server.
- Added Neptune data-access permissions to the EKS node role. A pod using the default service account in its namespace already gets valid credentials through the node role; this was verified from inside a pod.

**Signing proxy on the admin EC2 server**

- Deployed the official [aws-sigv4-proxy](https://github.com/awslabs/aws-sigv4-proxy) as a Docker container, using the AWS-published image from [ECR Public](https://gallery.ecr.aws/aws-observability/aws-sigv4-proxy).
- The container picks up the instance profile credentials automatically. No access keys are stored on the server.
- Runs as a systemd service, enabled to start automatically when the instance reboots.
- Developers and admin tools connect to the proxy instead of to Neptune directly. The proxy signs each request on the fly and forwards it to Neptune.

**Developer access path**

1. The developer opens an SSH tunnel from their workstation to the proxy port on the admin EC2 server (or connects to the proxy locally when working on the admin server).
2. The request travels down the tunnel and reaches the proxy.
3. The proxy signs it with SigV4, using the instance profile credentials.
4. Neptune receives a valid signed request.

One setting matters here: the client must not route this traffic through a corporate HTTP proxy, or the connection is interrupted. Add `localhost` and `127.0.0.1` to `no_proxy` (or disable the proxy for that session).

**Existing admin and data-loading scripts keep working unchanged.** They point at the local proxy instead of the Neptune endpoint. The alternatives, [awscurl](https://docs.aws.amazon.com/neptune/latest/userguide/iam-auth-connect-command-line.html) or fetching STS credentials per script, would have meant rewriting those scripts.

## Development team action items

These are the only tasks standing between us and IAM auth. Credentials are already available to every pod through the EKS node role, so no new secrets, roles or Kubernetes objects are needed. The work is in application code.

- [ ] **Inventory Neptune clients.** List every custom application and job on EKS that connects to Neptune, with its query language (Gremlin, openCypher, SPARQL) and transport (HTTPS, WebSocket).
- [ ] **Add SigV4 signing to each client.** Use the AWS SDK default credential provider chain (boto3 in Python) to obtain credentials, and sign every request for the service name `neptune-db` in the cluster's region. Signatures go in the HTTP request headers, and in the WebSocket handshake headers for Gremlin connections.
- [ ] **Do not hard-code credentials.** The default provider chain picks up the node role automatically. Credentials rotate, so fetch them through the SDK at signing time rather than caching them at startup.
- [ ] **Reconnect cleanly.** Long-lived WebSocket connections should re-sign when they reconnect, so a connection that drops after credentials rotate comes back with a fresh signature.
- [ ] **Test against the cluster before the switch.** Signed requests are accepted while IAM auth is still off, so each app can ship and run in production ahead of the cutover with zero risk.
- [ ] **Confirm readiness to DevOps** for each app, so the cluster change can be scheduled.
- [ ] **Join the cutover window** to watch application logs for authentication errors (HTTP 403) right after the switch.

**Starting point: the proof-of-concept app.** DevOps has a working test application that signs requests using [requests-auth-aws-sigv4](https://github.com/andrewjroth/requests-auth-aws-sigv4), a small wrapper around boto3 credentials. It follows the patterns in AWS's own [SigV4 signing examples](https://github.com/aws-samples/sigv4-signing-examples). For an app already using `requests`, the change is roughly:

```python
import requests
from requests_auth_aws_sigv4 import AWSSigV4

# Credentials come from the node role via the boto3 default provider chain
auth = AWSSigV4("neptune-db", region="<cluster-region>")

resp = requests.post(
    "https://<neptune-endpoint>:8182/openCypher",
    data={"query": "MATCH (n) RETURN count(n)"},
    auth=auth,
)
```

Ask DevOps for the full proof-of-concept code and a walkthrough.

## Why this design

Signing in application code on EKS, plus one signing proxy confined to the admin server, is the smallest and most secure setup that meets the requirement. Each alternative adds moving parts or widens access without adding protection.

| Option | What it would take | Main problem | Decision |
| --- | --- | --- | --- |
| **Signing in app code + node role (chosen)** | A few lines of SDK code per app; credentials already on the node | None significant; one-time code change | **Adopt** |
| IRSA (IAM Roles for Service Accounts) | OIDC provider, a role and trust policy per workload, annotated service accounts per namespace | Overhead far beyond the need; apps still have to sign in code | Reject |
| Signing proxy hosted in EKS | A proxy Deployment and Service inside the cluster | Any pod that can reach it gets signed access to Neptune | Reject |
| Sidecar signing proxy per pod | A proxy container injected into every Neptune client pod | Rewires pod traffic; more to run, debug and upgrade | Reject |

**IRSA is overkill for this purpose.** IRSA earns its keep when many workloads need different, tightly scoped AWS permissions. Here the need is one permission, Neptune data access, for a small set of apps. IRSA would add an OIDC identity provider, a role and trust policy per workload, and service account annotations to maintain in every namespace, and every new app or namespace would add more. It also would not remove the code change: the app must still sign its requests. The node role already delivers the same credentials with nothing new to manage.

**A signing proxy inside EKS would leave Neptune wide open.** A proxy signs whatever it receives. Placed in the cluster, it would turn "can reach this Service" into "can query Neptune" for every pod, namespace and compromised container with a network path to it. IAM auth would exist on paper while the proxy bypassed it. Keeping the only proxy on the admin EC2 server limits signed access to people who already have SSH access to that host, a small, audited group behind existing controls.

**App code changes beat the sidecar pattern.** A sidecar means an extra container in every Neptune client pod, redirecting the app's traffic through localhost, plus extra CPU and memory, its own health checks, startup ordering, and image upgrades to track. When a query fails, there is another hop to troubleshoot. Signing in code uses the AWS SDK the apps already depend on, adds no runtime components, and keeps pod networking unchanged. It is also the pattern AWS documents and provides examples for.

## Cutover sequence

The switch happens only after every client is confirmed signing, so there is no window of downtime.

1. **Dev team** ships SigV4 signing in each Neptune client app and deploys to production (works while IAM auth is still off).
2. **Dev team** confirms each app is signing; **DevOps** confirms developers and admin scripts are using the admin-server proxy.
3. **DevOps and dev team** agree a change window.
4. **DevOps** modifies the Neptune DB cluster to enable IAM database authentication.
5. **Both teams** watch application logs and run smoke queries through each path (EKS app, developer tunnel, admin scripts).
6. **Rollback if needed:** DevOps disables IAM auth on the cluster to restore unsigned access while any failing client is fixed.

## References

- [aws-sigv4-proxy (AWS Labs, GitHub)](https://github.com/awslabs/aws-sigv4-proxy)
- [aws-sigv4-proxy container image (ECR Public Gallery)](https://gallery.ecr.aws/aws-observability/aws-sigv4-proxy)
- [Connecting to Neptune with IAM from the command line (AWS docs)](https://docs.aws.amazon.com/neptune/latest/userguide/iam-auth-connect-command-line.html)
- [requests-auth-aws-sigv4 (GitHub)](https://github.com/andrewjroth/requests-auth-aws-sigv4)
- [SigV4 signing examples (AWS Samples, GitHub)](https://github.com/aws-samples/sigv4-signing-examples)
