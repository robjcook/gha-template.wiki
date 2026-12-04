Neptune IAM Authentication

Neptune’s IAM toggle is a cluster-wide switch, it introduces an important operational hurdle as soon as enable it Neptune immediately rejects any connection that isn't signed via AWS Signature Version 4 (SigV4)

Cutover without causing downtime EKS apps or admin tools/tunnels must implement changes across all client sources before making the configuration switch

Custom apps on EKS must pass a SigV4-signed request utilize AWS SDK credential provider to inject the signature into the headers/web-sockets on connection

Developer connections tunneled through the EC2 instance cannot natively sign queries so implementing signing proxy on the admin host EC2 which utilizes the instance profile's credentials

Admin EC2 Server Utilities and Port-Forwarded Tunnels
Admin jump server utilizes the aws-sigv4-proxy running as container on the instance

https://github.com/awslabs/aws-sigv4-proxy

https://gallery.ecr.aws/aws-observability/aws-sigv4-proxy

Also could install and utilize awscurl or STS process but requires updating already established data loading and administrative scripts.

https://docs.aws.amazon.com/neptune/latest/userguide/iam-auth-connect-command-line.html

Created IAM policies and EC2 instance profile adjustments.

Attached IAM Instance Profile containing the data-access policy to the admin EC2 instance.

Established signing proxy deployment. Instead of exposing raw port directly to Neptune, configure developers to port-forward to a lightweight proxy running on the admin EC2 server that intercepts traffic, signs it on the fly and forwards it to Neptune.

Run the official AWS SigV4 proxy directly on the admin EC2 instance as a background systemd service.

Install SigV4 Proxies and establish the proxy structures on the admin EC2 cluster to ensure operators are prepared to use signed requests.

Developers working from their local workstations tunnel to the remote proxy SSH tunnel or target proxy locally from admin EC2 instance, ensure proper proxy settings otherwise connection is interrupted (since proxied can set no_proxy for localhost).

Request travels down the SSH tunnel, hits proxy on the admin EC2, gets signed by aws-sigv4-proxy using the EC2 instance profile, and reaches Neptune with valid SigV4 request.

Docker container runs on admin EC2 using the official ECR image directly. Ensure not using any proxies so traffic tunnel directly to admin EC2 proxy or set no_proxy.

Docker automatically uses the EC2 Instance Profile credentials.

Configured the systemd services, enable the service to start automatically on EC2 reboot

Amazon EKS Configuration

Node role added Neptune auth and default service account in namespaces with node role works from pod but it would still require custom python app to use boto3 to sign the requests to Neptune.

Application source code must be updated to enable the AWS signing extensions.

Update custom applications to support AWS SigV4 signing hooks.

Coordinate to modify the Neptune DB cluster to enable IAM database authentication.

Proof of concept test application

Utilizes boto3 wrapper library

https://github.com/andrewjroth/requests-auth-aws-sigv4

Which was built based around signing examples provided by AWS

https://github.com/aws-samples/sigv4-signing-examples