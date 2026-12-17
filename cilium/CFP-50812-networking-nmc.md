# CFP-50812: Networking for pods on near-memory compute (NMC) devices

**SIG:** SIG-Agent, SIG-DATAPATH

**Begin Design Discussion:** 2026-12-09

**Cilium Release:** 1.21

**Authors:** Balakrishna Bhamidipati <bbhamidipati@marvell.com>, Vijay Ram Inavolu <vinavolu@marvell.com>

**Status:** Draft

**Related Issue:** [cilium/cilium#50812](https://github.com/cilium/cilium/issues/50812)

## Summary

cilium-agent on the host provides networking for pods that run on a headless
near-memory compute device. Applications in the cluster reach those workloads at
the pod IP, or through a Service that selects the pod. Workloads on the device
reach cluster services, such as etcd. No changes to the workload. Kubernetes
schedules the pods onto the device via a Virtual Kubelet (VK) node. The agent
owns the endpoint, the pod IP, and the identity. The device runs no Cilium
component and is not a Cilium node. The pod's path to the cluster is the host
end of a virtio pair.

## Motivation

CXL memory expansion is easing the memory crunch in AI systems. Near-memory
compute (NMC) devices add compute beside that memory, so applications such as
vector search and KV caching can process data where it is stored.

Those devices usually have no network port, only a virtual link to the host. A
pod on the card still needs a pod IP, a Cilium identity, L3/L4 policy, and a
Service backend. DRA can discover the device and a Virtual Kubelet (VK) can
start the pod. The packet path is a virtio link whose other end is on the
device. The usual workaround is a proxy pod on the host: traffic ends at the
proxy and is relayed to the card.

![](./images/CFP-50812-proxy.png)

Drawbacks of the proxy:

- The network behind the proxy is not routable in the cluster.
- The client connection ends at the proxy, and a userspace relay copies bytes to
  a second connection.
- The process on the device is outside the pod lifecycle.
- The workload has no pod IP. Clients must be pointed at the proxy address.

Cilium already owns IPAM, identity, policy, and load balancing on the host.
Those apply to a pod that runs on the same node as the agent and has a veth pair
whose peer netns is local. An NMC pod is outside both assumptions. Its nodeName
is the VK node, and the peer interface lives on the device. Missing primitives
are an NMC pod watcher that writes the VK node's pods into k8s-pods, and
datapath for an endpoint with no peer netns.

## Goals

- cilium-agent on the host owns the endpoint, the pod IP, and the identity for a
  pod scheduled on the NMC device via VK node.
- The agent's datapath mode stays veth or netkit. Endpoints for pods on this
  host are unchanged. An NMC pod is an endpoint on the host-side virtio.
- Applications in the cluster can reach workloads on the NMC device at the pod
  IP, or through a Service that selects the pod. Workloads on the device can
  reach cluster services, such as etcd. No changes to the workload.
- The agent enforces L3/L4 policy, load-balances Services, and Hubble on that
  agent shows flows for the NMC pod under its own identity.

## Non-Goals

- Running Cilium on the NMC device. No cilium component runs on the device. The
  device will not become a cilium node.
- Ingress L7 policy and ingress proxy redirect support. The peer netns is on the
  device, so delivery cannot use ctx_redirect_peer. local_delivery skips the
  policy tail call, where those redirects run.
- Socket LB for NMC pods. The pod’s sockets are on the device, and Cilium’s
  socket-LB programs are attached only to host cgroups. bpf_lxc on the host-side
  virtio translates the ClusterIP per packet.
- The DRA driver, VK, and nmc-agent (device runtime). They stay outside Cilium.
  Host plugin nmc-cni can be part of upstream.

## Proposal

### Overview

Cilium agent represents each pod as an endpoint on the node: a security
identity, a pod IP, and eBPF programs on that pod’s host interface. Those
programs enforce network policy and, when routing is enabled, forward the
packet.

An NMC pod is scheduled onto a VK node and has no veth. Its path to the cluster
is a virtio pair: one end on the host, one end in the pod namespace on the
device. cilium-agent on the host creates endpoint for the host-side virtio and
provides networking. Same Cilium endpoint object, pointed at the host-side
virtio instead of a veth. A watcher for the VK node writes that node's pods into
k8s-pods. The datapath attaches to that virtio. The peer netns is on the device,
so delivery cannot enter it.

Cilium-agent on host allocates the pod IP. nmc-agent is the device runtime. On
sandbox setup it configures the pod IP and the Cilium pod gateway on the
device-side virtio. VK writes that address to status.podIP and status.podIPs
before it marks the pod Ready. Kubernetes publishes the pod in EndpointSlices,
the backend list for a Service. Applications reach the workload at that address
or through a Service, and the workload uses the gateway to reach cluster
services such as etcd.

dra-cxl-driver only discovers and provisions the NMC virtio ports. It is not a
CNI and does not provide networking for the NMC pods. The driver will manage
only a local management interface from vk-nmc to nmc-agent on the device.

vk-nmc is the Virtual Kubelet and the NMC provider. It runs as a pod on that
host, registers a VK node for the NMC device. Manages pod lifecycle on that
node.

nmc-cni is the host plugin that calls the agent's existing IPAM and endpoint
APIs.

Cilium diff, summed from the per-file tables in sections 1 to 7. The BPF change
is the small part. The pod watcher is the bulk, and it starts only after vk-nmc
calls the watch API.

| Module | Diff | Purpose |
| --- | --- | --- |
| BPF datapath bpf/lib/eps.h +1; bpf/lib/local_delivery.h +18/−3; bpf/bpf_lxc.c +15/−2 | +34-5 | local_delivery redirects to the virtio ifindex and skips the policy tail call. Per-packet LB still translates a local-redirect service when socket_lb_bypassed is set. |
| Endpoint attach and restoreproperty.go +5; cache.go +4; lxcmap.go +8; endpoint.go +26/−3; loader/endpoint.go, tc.go +61/−1; loader/host.go, loader.go +49/−3; endpoint_restore.go +29/−4; linux/config/config.go +21; datapath/config/endpoint.go, lxc_config.go +9/−1; loader/template.go +13/−1 | +225, -13 | property-nmc-pod-ep on the endpoint and the lxc map, leave the virtio up on delete, skip the veth/netkit kind check during restore, skip bpf_host on that ifindex, compile the per-packet LB header for the endpoint, and restore the endpoint when the pod is on the VK node. |
| Pod watcher and APInmc_pods_ctl.go +382; client/nmc_pods.go, client.go +101/−1; nmc_pods.go +94; statedb.go +83/−10; pods.go +10/−8; cells.go +7/−2 | +677,-21 | One k8s-pods reflector per VK node. Start and stop come from the watch API. The local row gets this host's node IP in status.hostIP, and a host relist leaves those rows in place. |

### Architecture

![](./images/CFP-50812-architecture.png)

On the default path, kubelet calls cilium-cni. cilium-cni creates the veth or
netkit pair and calls the host cilium-agent. The agent's pod reflector watches
pods with spec.nodeName for this host and stores those pods in k8s-pods. The
agent attaches cil_from_container to the host end of the pair. With BPF host
routing, local_delivery tail-calls the destination policy program, and that
program calls ctx_redirect_peer into the peer netns. cil_to_container is not
attached.

On the NMC path, dra-cxl-driver, vk-nmc, and nmc-agent stay outside cilium. the
dra-cxl-driver runs as a daemonset on the host. If a host has NMC device, its
kubelet plugin discovers the NMC device's compute, memory, and virtio interfaces
and publishes them as ResourceSlices. vk-nmc pod requests them via a claim.
Scheduler places the vk-nmc on the host which has the resources. It picks
devices from that pool and writes claim.Status.Allocation. After that, the
kubelet calls PrepareResourceClaims with allocated virtio interfaces. Then
prepares CDI environment spec with the interface names. Writes the environment
into container spec.

During CreateContainer, the driver's NRI plugin reads CDI environment. vk-nmc
holds two claims. The management claim contains only the management port and
sets networkMode: pod-netns. Prepare injects CXL_VIRTIO_MGMT_IFACE and
CXL_VIRTIO_MGMT_NETNS=pod. The dracxl NRI hook moves that interface into the
vk-nmc netns and assigns 192.168.1.1/24. vk-nmc uses it to reach nmc-agent. On
StopContainer, the hook moves the interface back to the host netns. Kubelet
releases the claim on UnprepareResourceClaims. The compute claim contains the
compute device and the data ports and sets networkMode: allocate-only. Prepare
injects CXL_VIRTIO_DATA_IFACES. Those interfaces stay in the host netns with no
address. vk-nmc leases one to each NMC pod, and nmc-cni creates the Cilium
endpoint on it.

Vk-nmc owns the pod lifecycle on that node. It reads the device CPU and memory
from nmc-agent, which runs on the device, and registers a VK node through the
Kubernetes API. The node's capacity is that CPU and memory. Workloads can be
scheduled as pods using the nodeSelector in pod spec. vk-nmc calls POST
/v1/nmc-pod-watch/start with the VK node name. The agent starts one pod
reflector for that node. Each pod event writes a row into k8s-pods. The host
reflector does not see these pods, because their spec.nodeName is the VK node.

A user deploys a pod and the scheduler places it on that node. On create, vk-nmc
leases one data virtio interface to the pod. The interface stays in the host
default namespace and is marked allocated in vk-nmc. vk-nmc calls nmc-cni for
CNI ADD, then calls nmc-agent over the management virtio interface to create the
sandbox and start the containers. vk-nmc reads the CNI ADD reply and publishes
those addresses to Kubernetes as status.podIP and status.podIPs before it marks
the pod Ready, so the pod is published in EndpointSlices. If CNI ADD succeeds
and sandbox create fails, vk-nmc calls CNI DEL and releases the port before it
reports the pod failed. On delete, it stops the containers, calls CNI DEL. It
removes the sandbox through nmc-agent and releases the port. It reports the pod
status back to the API.

The Cilium agent on the host owns networking for the NMC pods. No Cilium
component runs on the device. The datapath mode stays veth or netkit. When
nmc-cni calls the agent, the agent looks up k8s-pods for the pod info. Then it
allocates the pod IP from this node's pool, assigns a security identity from the
pod labels, and creates an endpoint on the host-side virtio. EndpointCreate
carries the device-side virtio MAC. Delivery toward the device uses that MAC
from the endpoint map. The endpoint's BPF programs enforce network policy, apply
NAT, load-balance Services, and forward the packet onto the virtio pair. The
agent writes a CiliumEndpoint whose nodeName and Networking.NodeIP are this
host. Other nodes watch that CiliumEndpoint and write the pod IP to this host's
node IP into their own ipcache, then tunnel to that node IP. The VK node runs no
agent and holds no pod CIDR.

nmc-agent is the runtime on the device. On sandbox create it creates the pod
netns on device, moves the device-side virtio into it as eth0, and sets
deviceMTU and routeMTU. From the IPAM result it configures the pod IP and the
gateway on that interface. The gateway is the host IPv4 router address.
cil_from_container answers ARP for that address with the host-side virtio MAC.
The device-side MAC is the MAC passed to EndpointCreate. create-container pulls
the image and start-container runs the container in that netns. On delete,
nmc-agent moves the device-side virtio back to the device root netns, removes
its address, and deletes the pod netns. If the port does not return to the root
netns, the pod netns is kept.

### Cilium Changes

#### 1. VK node pod watcher

During its bring-up, vk-nmc sends POST /v1/nmc-pod-watch/start with { "node":
"\<vk node\>" }. The agent starts one pod reflector for that node, using the
field selector spec.nodeName=\<vk node\>. The reflector lists the pods on that
node and then receives their create, update, and delete events. Each event
writes an agent-local slim pod into k8s-pods. The existing reflector keeps
spec.nodeName=\<host node\>. Its QueryAll on relist replaces only the host's
rows and leaves the VK rows in place.

On the agent-local copy, hostIP of the pod points to host's routable node
address. The Kubernetes API object is not written back. Each pod row stores:

| Metadata | name, namespace, UID, labels, annotations |
| --- | --- |
| Spec | nodeName, hostNetwork, container ports |
| Status | phase, podIP, podIPs, hostIP (-> host node IP, not VK node IP) |

On teardown, vk-nmc lists the pods still scheduled on that node. If any remain,
DELETE /v1/nmc-pod-watch/{node} returns NMCPodsRemain and the agent leaves the
watcher running. If none remain, the agent stops that watcher and removes its
rows from k8s-pods. Calls to the agent are over existing agent socket
/var/run/cilium/cilium.sock, via a hostPath mount.

| API |   |   |
| --- | --- | --- |
| pkg/k8s/tables/nmc_pods_ctl.go | +382 | Start and stop one pod reflector (NMC pod watcher) per VK node. |
| pkg/client/nmc_pods.go, client.go | +101-1 | Add NMCPodsStart and NMCPodsStop on the client. |
| daemon/cmd/cells.go | +7,-2 | configureAPIServer registers POST /v1/nmc-pod-watch/start and DELETE /v1/nmc-pod-watch/{node}, and NMCPodCell so restore can start the watcher again. |
| Watcher |  |  |
| pkg/k8s/tables/nmc_pods.go | +94 | prepareNMCPod mirrors VK node's pods into k8s-pods and set status.hostIP on the local copy. |
| pkg/k8s/statedb.go | +83,-10 | RegisterReflector runs the NMC pod watcher on k8s-pods and mark its initializer done at registration. |
| pkg/k8s/tables/pods.go | +10,-8 | podReflectorConfig limit the host reflector's QueryAll to the host node's pods, so a relist replaces those rows and leaves VK-node rows in k8s-pods. |

#### 2. IPAM and the ipcache entry

nmc-cni requests the address from the host cilium-agent with IPAMAllocate,
passing the pod namespace and name. The agent allocates from this node's pod
CIDR. If a user selects another pool with the annotation ipam.cilium.io/ip-pool,
nmc-cni copies that annotation into IPAMAllocate. With no annotation, the
install does not need ipam.mode=multi-pool.

During NMC pod setup, nmc-cni reads deviceMTU and routeMTU from the ConfigGet
response it already fetches. deviceMTU is the link MTU. routeMTU is the
default-route MTU, which is smaller when tunneling or encryption is on. nmc-cni
sets deviceMTU on the host virtio link. nmc-agent sets deviceMTU on the
device-side virtio and routeMTU on the pod's default route.

Other nodes that send traffic to an NMC pod encapsulate to this host's node IP.
That address is routable. The VK node is not the tunnel target. The target is
the CiliumEndpoint NodeIP written by the agent that owns the endpoint. The NMC
pod watcher inserts the pod into k8s-pods and sets status.hostIP on that local
row to this host's node IP. updatePodHostData publishes that host IP into this
agent's ipcache. Other nodes encapsulate to this host because the CiliumEndpoint
NodeIP is this host's node IP. Traffic that originates on the host uses the
local endpoint map and does not take this overlay hop.

#### 3. Endpoint Create

The CNI calls EndpointCreate on the cilium-agent to create an endpoint for the
host-side virtio. The flags below apply only to this endpoint. Other endpoints
on the host are unchanged.

RequireEgressProg the agent attaches cil_to_container to the TC egress hook of
this endpoint's host interface. A veth endpoint leaves the field false. With BPF
host routing, delivery into a veth pod is the policy tail call and then
ctx_redirect_peer, so the host veth egress hook never runs.

RequireBPFRouting This endpoint's bpf_lxc is built with enable_bpf_routing.
\--enable-endpoint-routes stays off.

property-nmc-pod-ep builds this endpoint's bpf_lxc with the per-packet LB path.
With socket LB full, ENABLE_PER_PACKET_LB is otherwise false. socket_lb_bypassed
stops the local-redirect skip in __per_packet_lb_svc_xlate. The agent writes
ENDPOINT_F_NO_REDIRECT_PEER on the lxc map entry. local_delivery sees that flag
and ctx_redirects to the virtio ifindex, instead of calling policy tail call. A
veth endpoint still tail-calls policy and uses ctx_redirect_peer.

On EndpointCreate, the agent looks up the pod in k8s-pods by namespace and name.
It takes the labels from that row and allocates the security identity from them
while it creates the endpoint. A missing row does not fail the call. The
endpoint is created with the init identity until the row is present.

The endpoint is stored in the lxc map with the pod IP, the host ifindex, the
device-side MAC, and ENDPOINT_F_NO_REDIRECT_PEER. The agent compiles bpf_lxc.c
against the endpoint header once and caches the object. A later virtio endpoint
with the same header reuses it.

| Endpoint property | Diff | Purpose |
| --- | --- | --- |
| pkg/endpoint/types/property.go | +5 | Introduce property-nmc-pod-ep. |
| pkg/endpoint/cache.go | +4 | lxcMap.getBPFValue calls epInfoCache.NoRedirectPeer, which reads property-nmc-pod-ep while the endpoint is written into the lxc map. |
| pkg/maps/lxcmap/lxcmap.go | +8 | lxcMap.getBPFValue sets ENDPOINT_F_NO_REDIRECT_PEER on the lxc map value when property-nmc-pod-ep is set. |

Delete removes the endpoint and the programs. Leave the virtio interface up when
property-nmc-pod-ep is set.

| File | Diff | Purpose |
| --- | --- | --- |
| pkg/endpoint/endpoint.go | +26, -3 | Endpoint.Delete skips setDown when property-nmc-pod-ep is set, so the virtio stays up. Unload and deleteMaps still run. |

Endpoint create starts a regeneration at RegenerateWithDatapath. The first BPF
attach is ReloadDatapath, which calls reloadEndpoint. Restore, a
device-configuration change, and an MTU-table change use that same level, so
reloadEndpoint runs again. For an endpoint with property-nmc-pod-ep,
reloadEndpoint calls detachHostNetdev and then attaches cil_from_container on
ingress and cil_to_container on egress.

attachNetworkDevices runs on a later host reload. skipBPFHostAttach skips an
ifindex already in the lxc map and does not check link type. That ifindex is the
endpoint device, so the netdev hooks stay off that NIC. A virtio device whose
ifindex is not in the lxc map keeps bpf_host when device detection selects it.

| Datapath Attach |   |   |
| --- | --- | --- |
| pkg/datapath/loader/endpoint.go, tc.go | +61, -1 | reloadEndpoint calls detachHostNetdev when  nmcPodEndpoint sees property-nmc-pod-ep, then attaches the container programs. |
| pkg/datapath/loader/host.go, loader.go | +49, -3 | attachNetworkDevices calls skipBPFHostAttach and skips an ifindex  already present in the lxc map.  It does not check link type. |

#### 4. Endpoint Restore

Restore runs at agent restart and does not read the device table by device
controller. readOldEndpointsFromDisk loads the saved endpoints through
endpoint.ReadEPsFromDirNames. RestoreOldEndpoints then calls NMCPods.Restore
before validateDatapathModeCompatibility.

That check calls GetLinkCompatibility, which reads link.Type() and requires it
to equal the operational mode, veth or netkit. A mismatch stops the agent. An
endpoint with property-nmc-pod-ep is skipped before that call, so a virtio port
is restored without a kind comparison.

POST /v1/nmc-pod-watch/start calls NMCPods.Start, which saves the VK node name
in \<state-dir\>/nmc-pod-nodes.json. On restart NMCPods.Restore reads that file
and starts one pod reflector per name, with field selector spec.nodeName=\<vk\>.
Each reflector lists the pods from the API into the k8s-pods table and
WaitForSync returns after that first list.

validateEndpoint runs for each endpoint. That calls getPodForEndpoint, which
waits for the local pod cache and looks up namespace/name in k8s-pods. A missing
row or a pod scheduled on another node drops that endpoint. An NMC endpoint is
kept when the row's node name is the VK node.

| Restore | diff | Purpose |
| --- | --- | --- |
| daemon/cmd/endpoint_restore.go | +29, -4 | RestoreOldEndpoints calls NMCPods.Restore for the saved VK nodes. getPodForEndpoint accepts an endpoint that already has property-nmc-pod-ep when its pod is in k8s-pods and spec.nodeName is the VK node. |

#### 5. Routing on the virtio device

![](./images/CFP-50812-virtio-routing.png)

For a local pod, RequireRouting stays on, so cil_from_container forwards the
packet after egress policy. A local destination is looked up in the lxc map. For
ingress, local_delivery fills the metadata and tail-calls the destination policy
program. That program calls ctx_redirect_peer, which enters the pod netns and
injects the packet on the veth peer receive path. For NMC pod, a packet leaving
the device is forwarded by cil_from_container. ENABLE_ROUTING makes that forward
run after egress policy:

- Local destination: ipv4_local_delivery / ipv6_local_delivery, then
  ctx_redirect or ctx_redirect_peer to the destination ifindex based on
  interface type.
- Remote node, tunnel mode: encapsulate in the same program.
- Tunnel mode, external packet or native routing: fib_redirect in the same
  program.
- Remaining packets are returned to the stack.

A packet towards the device is handled by cil_to_container. It enforces ingress
policy and reverse NAT, then returns CTX_ACT_OK. local_delivery sees ENDPOINT_F_
NO_REDIRECT_PEER and skips the policy tail call. It uses ctx_redirect to the
virtio ifindex.

Local delivery for a packet already in BPF (cil_from_container on another pod,
cil_from_netdev on the physical NIC, or the overlay program) looks up the pod IP
in the endpoint map, rewrites the MACs from that entry, and ctx_redirect onto
the virtio ifindex because ENDPOINT_F_NO_REDIRECT_PEER flag is set.

A packet that starts in the host stack follows the existing pod-CIDR route out
cilium_host. cil_from_host is attached on that device’s egress and, because
from_host is true, looks up the endpoint and calls ipv4_local_delivery even when
BPF host routing is off. The same endpoint flag selects ctx_redirect onto the
virtio ifindex.

| BPF |   |   |
| --- | --- | --- |
| bpf/lib/eps.h | +1 | Define ENDPOINT_F_NO_REDIRECT_PEER. |
| bpf/lib/local_delivery.h | +18,-3 | When ENDPOINT_F_NO_REDIRECT_PEER is set, local_delivery skips the policy tail call and ctx_redirects to the virtio ifindex. Not ctx_redirect_peer. |

#### 6. Service translation on the virtio endpoint

![](./images/CFP-50812-service-lb.png)

For a local pod, the socket cgroup hooks are on the host, so socket LB attaches
there and does the translation. On connect and sendmsg, __sock4_xlate_fwd in the
cgroup hooks looks up the service map and the backend map and rewrites the
ClusterIP to the backend pod IP. On recvmsg, __sock4_xlate_rev rewrites the pod
IP back to the ClusterIP. The packet on the lxc carries the backend pod IP.

An NMC pod's sockets are on the device, so those host cgroup hooks never see
them. bpf_lxc on the host-side virtio translates with per-packet LB.

NMC pod as the server. Another node calling a Service whose backend is the pod
on the device. ClusterIP to pod IP happens on the client node, in its socket LB
or its own bpf_lxc, before the tunnel. The packet arrives here with the pod IP
as the destination. cil_from_netdev on the physical NIC redirects it to the
virtio ifindex. cil_to_container on that device applies ingress policy. Hence,
no translation is required for the packet here.

NMC pod as the client. Pod on the device calling a ClusterIP. The packet enters
the host on the virtio with the ClusterIP still as the destination.
cil_from_container runs __per_packet_lb_svc_xlate_* and rewrites the ClusterIP
to the backend pod IP. The reply hits cil_to_container and lb4_rev_nat restores
the ClusterIP before the packet goes back to the device.

Inside __per_packet_lb_svc_xlate_{4,6}, a local-redirect service is skipped when
socket LB is full. For NMC pods, socket LB never runs and that path tail-calls
conntrack with the ClusterIP still as the destination and ENABLE_ROUTING then
forwards that address. A ClusterIP has no pod route, so the forward misses.
socket_lb_bypassed turns that skip off, so per-packet LB set by
ENABLE_PER_PACKET_LB translates the local-redirect service here.

| File | Diff | Purpose |
| --- | --- | --- |
| bpf/bpf_lxc.c | +15,-2 | With ENABLE_SOCKET_LB_FULL and LRP, __per_packet_lb_svc_xlate_4 and _6 skip a local-redirect service. socket_lb_bypassed turns that skip off, so lb4_local and lb6_local translate it. |
| pkg/datapath/linux/config/config.go | +21 | writeTemplateConfig writes #define ENABLE_PER_PACKET_LB 1 when property-nmc-pod-ep is set, so per-packet LB is compiled when ENABLE_SOCKET_LB_FULL leaves that macro unset. |
| pkg/datapath/config/endpoint.go, lxc_config.go | +9, -1 | config.Endpoint sets socket_lb_bypassed from GetPropertyValue(property-nmc-pod-ep). |
| pkg/datapath/loader/template.go | +13, -1 | GetPropertyValue returns property-nmc-pod-ep so the template header carries the bit. |

#### 7. Hubble

Hubble stays on the host cilium-agent, and records ingress/egress of the pkts,
via bpf programs on host-side virtio. Trace, drop, and policy-verdict events
from that device are also recorded.

hubble observe on the host socket (/var/run/cilium/hubble.sock) and the Hubble
metrics server on that agent list the NMC pod with its own identity.

Hubble is enabled via existing agent flags - enable-hubble and hubble-metrics.

### Deployment

#### Deploy and cleanup

Deploy, in order:

- Install Cilium with the Helm values below.
- Deploy vk-nmc. It registers the VK node and calls POST
  /v1/nmc-pod-watch/start.
- Deploy the NMC pods with a nodeSelector to VK. They schedule onto that node.

Cleanup, in order:

- Delete the NMC pods. Pod delete releases the endpoint and the IPAM and removes
  the k8s-pod entry.
- Delete vk-nmc. With no pods left on the VK node, vk sends DELETE
  /v1/nmc-pod-watch/{node}.
- Uninstall Cilium.

A device reboot needs NMC pods and vk-nmc removed first.

#### Configuration

Cilium is installed with below helm config:

##### Helm

```yaml
bpf:
  masquerade: true
  hostLegacyRouting: false
routingMode: tunnel
kubeProxyReplacement: true
socketLB:
  enabled: true
hubble:
  enabled: true
```

##### Cilium agent flags

\--enable-bpf-masquerade=true

\--enable-host-legacy-routing=false

\--enable-endpoint-routes is off

\--kube-proxy-replacement=true

\--bpf-lb-sock=true

routing mode tunnel, tunnel protocol vxlan

\--enable-hubble=true

### Key Questions

Cilium supports netkit, does the NMC workload show up as a regular Linux device?

The interface shows up as a regular linux device with kind device. The interface
is a normal virtio_net device created after virtio_vdpa binds. Upstream
virtio_net never sets dev->rtnl_link_ops.

The datapath mode stays veth or netkit. The agent creates the endpoint and
attaches ingress and egress programs on that device. Endpoint restore and
attachSKBProgram are supported. Endpoint-mtu-updater is not supported due to
lack of access to peer namespace which is triggered when a selected device
(external device) MTU changes during autodetect mode.

The lifecycle hook (so the changes only run on nodes that have the
device/config)

Features are enabled on a cilium-agent, only when vk-nmc sends POST
/v1/nmc-pod-watch/start to it. Once NMC pods are removed, a DELETE
/v1/nmc-pod-watch/ {VK node} removes the pod watcher.

Only restore checks if \<state-dir\>/nmc-pod-nodes.json exists. If the file
exists it will start a NMC pod watcher for the VK Node. Refer Restore section.

Key Question: Does this feature need a helm flag?

A helm flag `nmc-networking` can be added, if not set, agents can ignore
nmc-pod-watch requests, and restore skips NMC pod endpoints.

### Impact: Datapath

A veth endpoint is unchanged. On a virtio endpoint, service translation is per
packet.

With RequireRouting false and BPF host routing off, a veth pod is reached
through its peer. But, for a virtio device, kernel forwards the packet from one
device to the other and rejected with ICMP host prohibited by the filter FORWARD
chain. \--enable-endpoint-routes must stay off to prevent overwriting the value.

The endpoint MTU updater does not run for these NMC pod endpoints. The agent
cannot see the peer netns.
