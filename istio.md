% kubectl logs -n istio-system $(kubectl get pod -n istio-system -l k8s-app=istio-cni-node --field-selector spec.nodeName=$NODE -o name) | grep -i -E "httpbin|error|warn|nft|iptables"
NativeNftables: false
ForceIptablesBinary:
NativeNftables: false
ForceIptablesBinary:
2026-12-01T20:06:26.194645Z     info    cni-agent       configuring host-level iptables rules (healthchecks, etc)
2026-12-01T20:06:26.194672Z     info    cni-agent       Adding host netnamespace iptables rules
2026-12-01T20:06:26.200053Z     info    cni-agent       Found residues of old iptables rules/chains, reconciliation is recommended      component=host
2026-12-01T20:06:26.200069Z     warn    cni-agent       reconcile is needed but no-reconcile flag is set. Unexpected behavior may occur due to preexisting iptables rules       component=host
2026-12-01T20:06:26.200071Z     info    cni-agent       Applying iptables chains and rules      component=host
2026-12-01T20:06:26.200081Z     info    cni-agent       Running iptables-nft-restore with the following input:
2026-12-01T20:06:26.207803Z     info    cni-agent       Running ip6tables-nft-restore with the following input:
2026-12-10T03:31:23.343152Z     info    cni-agent       Clean-state detected, new iptables are needed   ns=ambient-test name=http-echo-85d854894d-vckww
2026-12-10T03:31:23.343249Z     info    cni-agent       Applying iptables chains and rules      ns=ambient-test name=http-echo-85d854894d-vckww
2026-12-10T03:31:23.343287Z     info    cni-agent       Running iptables-nft-restore with the following input:
2026-12-10T03:31:23.347382Z     info    cni-agent       Running ip6tables-nft-restore with the following input:
2026-12-10T03:31:23.397569Z     info    cni-agent       Clean-state detected, new iptables are needed   ns=ambient-test name=http-echo-85d854894d-q489g
2026-12-10T03:31:23.397604Z     info    cni-agent       Applying iptables chains and rules      ns=ambient-test name=http-echo-85d854894d-q489g
2026-12-10T03:31:23.397636Z     info    cni-agent       Running iptables-nft-restore with the following input:
2026-12-10T03:31:23.400475Z     info    cni-agent       Running ip6tables-nft-restore with the following input:
2026-12-10T03:48:18.202893Z     info    cni-agent       adding pod to the mesh  ns=ambient-test name=httpbin-5695765667-dxqzn
2026-12-10T03:48:18.207079Z     info    cni-agent       Clean-state detected, new iptables are needed   ns=ambient-test name=httpbin-5695765667-dxqzn
2026-12-10T03:48:18.207107Z     info    cni-agent       Applying iptables chains and rules      ns=ambient-test name=httpbin-5695765667-dxqzn
2026-12-10T03:48:18.207147Z     info    cni-agent       Running iptables-nft-restore with the following input:
COMMIT  ns=ambient-test name=httpbin-5695765667-dxqzn
2026-12-10T03:48:18.210817Z     info    cni-agent       Running ip6tables-nft-restore with the following input:
COMMIT  ns=ambient-test name=httpbin-5695765667-dxqzn
2026-12-10T03:48:18.213101Z     info    cni-agent       sending pod add to ztunnel      uid=799af699-7e6d-4004-ada5-73fe25c79677 name=httpbin-5695765667-dxqzn namespace=ambient-test serviceAccount=httpbin conn_uuid=93e9ad97-5737-4a8c-afaf-6d0ee714d7a5
2026-12-10T03:48:26.552379Z     info    cni-agent       Clean-state detected, new iptables are needed   ns=ambient-test name=sleep-7bf44b8df8-9b7wm
2026-12-10T03:48:26.552411Z     info    cni-agent       Applying iptables chains and rules      ns=ambient-test name=sleep-7bf44b8df8-9b7wm
2026-12-10T03:48:26.552442Z     info    cni-agent       Running iptables-nft-restore with the following input:
2026-12-10T03:48:26.554874Z     info    cni-agent       Running ip6tables-nft-restore with the following input:

% kubectl logs -n istio-system $(kubectl get pod -n istio-system -l app=ztunnel --field-selector spec.nodeName=$NODE -o name) | grep -i -E "httpbin|inpod|netns|error"
  try_tcp_on_error: false
inpodUds: /var/run/ztunnel/ztunnel.sock
inpodPortReuse: true
2026-12-10T00:47:46.841379Z     info    inpod::workloadmanager  handling new stream
2026-12-10T00:47:46.918355Z     info    inpod::statemanager     received snapshot sent
2026-12-10T03:31:23.350647Z     info    inpod::statemanager     pod received, starting proxy    uid="a76c8c43-a22d-493c-8555-120ed9be7911" name="http-echo-85d854894d-vckww" namespace="ambient-test"
2026-12-10T03:31:23.403199Z     info    inpod::statemanager     pod received, starting proxy    uid="49d7f66e-b7a3-4d27-ad25-c45e0a0516d7" name="http-echo-85d854894d-q489g" namespace="ambient-test"
2026-12-10T03:41:30.863992Z     error   access  connection complete     src.addr=100.72.28.189:38956 src.workload="main-istio-gateway-bd7c896cd-qn7zr" src.namespace="istio-system" src.identity="spiffe://cluster.local/ns/istio-system/sa/main-istio-gateway" dst.addr=100.72.26.124:15008 dst.hbone_addr=100.72.26.124:5678 dst.service="http-echo.ambient-test.svc.cluster.local" dst.workload="http-echo-85d854894d-vckww" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/default" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10001ms" error="connection failed: deadline has elapsed"
2026-12-10T03:41:41.003412Z     error   access  connection complete     src.addr=100.72.28.189:39104 src.workload="main-istio-gateway-bd7c896cd-qn7zr" src.namespace="istio-system" src.identity="spiffe://cluster.local/ns/istio-system/sa/main-istio-gateway" dst.addr=100.72.22.248:15008 dst.hbone_addr=100.72.22.248:5678 dst.service="http-echo.ambient-test.svc.cluster.local" dst.workload="http-echo-85d854894d-q489g" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/default" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10001ms" error="connection failed: deadline has elapsed"
2026-12-10T03:48:18.213278Z     info    inpod::statemanager     pod received, starting proxy    uid="799af699-7e6d-4004-ada5-73fe25c79677" name="httpbin-5695765667-dxqzn" namespace="ambient-test"
2026-12-10T03:48:26.557819Z     info    inpod::statemanager     pod received, starting proxy    uid="cefbac51-f96f-4f3a-be5b-62cdf05f7cf2" name="sleep-7bf44b8df8-9b7wm" namespace="ambient-test"
2026-12-10T03:49:57.010466Z     error   access  connection complete     src.addr=100.72.25.22:41680 src.workload="sleep-7bf44b8df8-9b7wm" src.namespace="ambient-test" src.identity="spiffe://cluster.local/ns/ambient-test/sa/sleep" dst.addr=100.72.22.161:15008 dst.hbone_addr=100.72.22.161:8080 dst.service="httpbin.ambient-test.svc.cluster.local" dst.workload="httpbin-5695765667-dxqzn" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/httpbin" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10001ms" error="connection failed: deadline has elapsed"
2026-12-10T03:49:57.010731Z     error   access  connection complete     src.addr=100.72.25.22:54214 src.workload="sleep-7bf44b8df8-9b7wm" src.namespace="ambient-test" src.identity="spiffe://cluster.local/ns/ambient-test/sa/sleep" dst.addr=100.72.22.161:15008 dst.hbone_addr=100.72.22.161:8080 dst.service="httpbin.ambient-test.svc.cluster.local" dst.workload="httpbin-5695765667-dxqzn" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/httpbin" direction="outbound" bytes_sent=0 bytes_recv=0 duration="10003ms" error="http status: 503 Service Unavailable"
2026-12-10T03:50:28.743384Z     error   access  connection complete     src.addr=100.72.28.189:57962 src.workload="main-istio-gateway-bd7c896cd-qn7zr" src.namespace="istio-system" src.identity="spiffe://cluster.local/ns/istio-system/sa/main-istio-gateway" dst.addr=100.72.22.248:15008 dst.hbone_addr=100.72.22.248:5678 dst.service="http-echo.ambient-test.svc.cluster.local" dst.workload="http-echo-85d854894d-q489g" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/default" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10001ms" error="connection failed: deadline has elapsed"
2026-12-10T03:50:38.940389Z     error   access  connection complete     src.addr=100.72.28.189:57962 src.workload="main-istio-gateway-bd7c896cd-qn7zr" src.namespace="istio-system" src.identity="spiffe://cluster.local/ns/istio-system/sa/main-istio-gateway" dst.addr=100.72.22.248:15008 dst.hbone_addr=100.72.22.248:5678 dst.service="http-echo.ambient-test.svc.cluster.local" dst.workload="http-echo-85d854894d-q489g" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/default" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10000ms" error="connection failed: deadline has elapsed"
2026-12-10T03:51:28.769967Z     warn    access  connection failed       src.addr=100.72.25.22:33766 dst.addr=172.20.62.138:5678 direction="outbound" error="no healthy upstream: 172.20.62.138:5678"
2026-12-10T03:58:56.983873Z     error   access  connection complete     src.addr=100.72.28.189:49220 src.workload="main-istio-gateway-bd7c896cd-qn7zr" src.namespace="istio-system" src.identity="spiffe://cluster.local/ns/istio-system/sa/main-istio-gateway" dst.addr=100.72.26.124:15008 dst.hbone_addr=100.72.26.124:5678 dst.service="http-echo.ambient-test.svc.cluster.local" dst.workload="http-echo-85d854894d-vckww" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/default" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10001ms" error="connection failed: deadline has elapsed"
2026-12-10T04:18:22.686364Z     error   access  connection complete     src.addr=100.72.28.189:38956 src.workload="main-istio-gateway-bd7c896cd-qn7zr" src.namespace="istio-system" src.identity="spiffe://cluster.local/ns/istio-system/sa/main-istio-gateway" dst.addr=100.72.26.124:15008 dst.hbone_addr=100.72.26.124:5678 dst.service="http-echo.ambient-test.svc.cluster.local" dst.workload="http-echo-85d854894d-vckww" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/default" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10001ms" error="connection failed: deadline has elapsed"
2026-12-10T04:20:06.897355Z     error   access  connection complete     src.addr=100.72.28.189:49220 src.workload="main-istio-gateway-bd7c896cd-qn7zr" src.namespace="istio-system" src.identity="spiffe://cluster.local/ns/istio-system/sa/main-istio-gateway" dst.addr=100.72.26.124:15008 dst.hbone_addr=100.72.26.124:5678 dst.service="http-echo.ambient-test.svc.cluster.local" dst.workload="http-echo-85d854894d-vckww" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/default" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10001ms" error="connection failed: deadline has elapsed"
2026-12-10T04:20:17.050521Z     error   access  connection complete     src.addr=100.72.28.189:49220 src.workload="main-istio-gateway-bd7c896cd-qn7zr" src.namespace="istio-system" src.identity="spiffe://cluster.local/ns/istio-system/sa/main-istio-gateway" dst.addr=100.72.26.124:15008 dst.hbone_addr=100.72.26.124:5678 dst.service="http-echo.ambient-test.svc.cluster.local" dst.workload="http-echo-85d854894d-vckww" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/default" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10001ms" error="connection failed: deadline has elapsed"
2026-12-10T04:23:29.382930Z     warn    access  connection failed       src.addr=100.72.25.22:39082 dst.addr=172.20.194.39:8080 direction="outbound" error="no healthy upstream: 172.20.194.39:8080"
2026-12-10T04:23:53.288903Z     error   access  connection complete     src.addr=100.72.25.22:35922 src.workload="sleep-7bf44b8df8-9b7wm" src.namespace="ambient-test" src.identity="spiffe://cluster.local/ns/ambient-test/sa/sleep" dst.addr=100.72.22.161:15008 dst.hbone_addr=100.72.22.161:8080 dst.service="httpbin.ambient-test.svc.cluster.local" dst.workload="httpbin-5695765667-dxqzn" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/httpbin" direction="inbound" bytes_sent=0 bytes_recv=0 duration="10000ms" error="connection failed: deadline has elapsed"
2026-12-10T04:23:53.289118Z     error   access  connection complete     src.addr=100.72.25.22:43444 src.workload="sleep-7bf44b8df8-9b7wm" src.namespace="ambient-test" src.identity="spiffe://cluster.local/ns/ambient-test/sa/sleep" dst.addr=100.72.22.161:15008 dst.hbone_addr=100.72.22.161:8080 dst.service="httpbin.ambient-test.svc.cluster.local" dst.workload="httpbin-5695765667-dxqzn" dst.namespace="ambient-test" dst.identity="spiffe://cluster.local/ns/ambient-test/sa/httpbin" direction="outbound" bytes_sent=0 bytes_recv=0 duration="10002ms" error="http status: 503 Service Unavailable"

% kubectl debug -n ambient-test -it httpbin-5695765667-dxqzn --image=nicolaka/netshoot --target=httpbin --profile=netadmin -- sh -c 'iptables-save | grep -c ISTIO; nft list ruleset | grep -c -i istio'
Targeting container "httpbin". If you don't see processes from this container it may be because the container runtime doesn't support this feature.
Defaulting debug container name to debugger-7w87d.
24
# Warning: table ip mangle is managed by iptables-nft, do not touch!
# Warning: table ip nat is managed by iptables-nft, do not touch!
# Warning: table ip raw is managed by iptables-nft, do not touch!
# Warning: table ip6 mangle is managed by iptables-nft, do not touch!
# Warning: table ip6 nat is managed by iptables-nft, do not touch!
# Warning: table ip6 raw is managed by iptables-nft, do not touch!
24