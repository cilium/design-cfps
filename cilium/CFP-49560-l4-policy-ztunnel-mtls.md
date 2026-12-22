# CFP-49560: L4 Network Policy for ztunnel mTLS Traffic

**SIG: sig-policy, sig-datapath**

**Begin Design Discussion:** 2026-10-21

**Cilium Release:**

**Authors:** Alexander Lew (alexanderlew@microsoft.com), Tamilmani Manoharan (tamanoha@microsoft.com)

**Status:**

## Summary

When ztunnel mTLS is enabled, L4 network policy does not apply to traffic
between enrolled pods. ztunnel sends all encrypted traffic to port 15008, so
Cilium's policy checks see 15008 instead of the application port. This CFP
proposes that ztunnel keep the application port on the encrypted connection,
and that Cilium hand the allowed connection to ztunnel inside the destination
pod with a small BPF program. Policy is still enforced by the existing
datapath, unchanged.

## Motivation

Consider a namespace labelled `io.cilium/mtls-enabled=true` with this policy:

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: deny-pod-a-egress-to-pod-b-8080
spec:
  endpointSelector:
    matchLabels: {role: pod-a}
  egressDeny:
  - toEndpoints:
    - matchLabels: {role: pod-b}
    toPorts:
    - ports: [{port: "8080", protocol: TCP}]
```

Without ztunnel, pod-a cannot reach pod-b:8080. With ztunnel, it can:

```mermaid
sequenceDiagram
    participant A as pod-a app
    participant ZA as pod-a ztunnel
    participant P as Cilium policy
    participant ZB as pod-b ztunnel
    participant B as pod-b app
    A->>ZA: TCP to pod-b:8080 (captured in pod)
    ZA->>P: HBONE mTLS to pod-b:15008
    Note over P: Policy sees port 15008<br/>"deny 8080" does not match<br/>Hubble: L3-Only ... :15008 ALLOWED
    P->>ZB: allowed
    ZB->>B: plaintext to :8080 (connects)
```

The real port exists only inside the encrypted HBONE CONNECT request, so the
datapath cannot see it. Ingress policy on the destination is bypassed the same
way. Users who turn on mTLS silently lose L4 policy for enrolled pods.

## Goals

* Enforce existing L4 ingress and egress policy on ztunnel-encrypted TCP
  traffic between enrolled pods
* Show the application port, not 15008, in Hubble. We can perform
  observability by filtering on `.../mtls-enabled=true` in the from and to
  label: `hubble observe --protocol tcp --from-label
  k8s:io.cilium.k8s.namespace.labels.io.cilium/mtls-enabled=true --to-label
  k8s:io.cilium.k8s.namespace.labels.io.cilium/mtls-enabled=true`
* No change to the CiliumNetworkPolicy API
* Keep traffic encrypted from pod to pod
* No new Cilium config flag: this replaces the 15008 behavior whenever ztunnel is enabled
* Keep working across cilium-agent restarts without restarting pods

## Non-Goals

* L7 policy on encrypted traffic
* UDP
* Waypoints, ClusterMesh and multi-network
* Replacing ztunnel's in-pod iptables rules

## Proposal 1

### Overview

Two changes:

1. **ztunnel:** open the encrypted (outer) connection to `<pod-ip>:<app-port>`
   instead of `<pod-ip>:15008`. Prototype flag: `PRESERVE_HBONE_DEST_PORT=true`.
2. **Cilium:** when ztunnel is enabled, attach a BPF program inside
   each enrolled pod that hands the encrypted connection to ztunnel's 15008
   listener. It runs after policy and does not rewrite the packet.

An allowed connection from pod-a to pod-b:8081:

```mermaid
sequenceDiagram
    participant A as pod-a app
    participant ZA as pod-a ztunnel
    participant E as Source node policy
    participant I as Destination node policy
    participant T as pod-b tc ingress (new)
    participant ZB as pod-b ztunnel 15008
    participant B as pod-b app
    A->>ZA: TCP to pod-b:8081
    ZA->>E: HBONE mTLS to pod-b:8081
    Note over E: egress check on 8081
    E->>I: encrypted, port 8081
    Note over I: ingress check on 8081
    I->>T: SYN to pod-b:8081
    T->>ZB: bpf_sk_assign (no rewrite)
    ZB->>B: plaintext to :8081
```

The handoff is required. With the ztunnel change alone, denies are enforced
but every allowed enrolled connection fails, because the encrypted SYN hits
ztunnel's in-pod redirect for plaintext inbound traffic (15006).

### Datapath

New program `cil_ztunnel_inpod_steer`, attached to `eth0` ingress inside
each enrolled pod's network namespace with the loader's existing helper (tcx
when enabled and supported, else legacy tc):

```mermaid
flowchart TD
    P["Packet arrives on pod eth0"] --> S{"TCP SYN without ACK?"}
    S -- no --> N["Pass unchanged"]
    S -- yes --> E{"Source IP enrolled?<br/>meshed flag in cilium_ipcache_v2"}
    E -- no --> N
    E -- yes --> L{"ztunnel listening on :15008?"}
    L -- no --> D["Drop (fail closed)"]
    L -- yes --> A["bpf_sk_assign to listener and<br/>mark so iptables skips the 15006 redirect"]
```

Only the SYN needs this. After it, the kernel tracks the connection by its
real ports. No headers are rewritten, so no reverse NAT state is needed.
No new map: enrollment is a new `meshed` flag in the existing `cilium_ipcache_v2`.

#### Return traffic

Replies to the allowed connection above:

```mermaid
sequenceDiagram
    participant A as pod-a app
    participant ZA as pod-a ztunnel
    participant TA as pod-a tc ingress (new)
    participant E as Source node policy
    participant I as Destination node policy
    participant ZB as pod-b ztunnel 15008
    participant B as pod-b app
    B->>ZB: plaintext reply from :8081
    ZB->>I: HBONE mTLS reply from pod-b:8081
    Note over I: egress: matches conntrack, no new policy check
    I->>E: encrypted, port 8081
    Note over E: ingress: matches conntrack, no new policy check
    E->>TA: reply from pod-b:8081
    Note over TA: not a SYN without ACK
    TA->>ZA: passed unchanged
    ZA->>A: plaintext reply from pod-b:8081
```

Same as today: replies ride the conntrack entries created by the SYN. pod-b's
new program is not on this path because it runs on ingress only. pod-a is also
enrolled, so its copy sees every reply and passes it.

### Control plane

```mermaid
sequenceDiagram
    participant K as Kubernetes
    participant AG as cilium-agent
    participant POD as Enrolled pod netns
    K->>AG: namespace labelled mtls-enabled
    AG->>AG: mark its pod IPs meshed in cilium_ipcache_v2
    AG->>POD: on ztunnel enroll: attach program,<br/>add iptables ACCEPT rule
    Note over AG,POD: agent restart: update attachment in place,<br/>no pod restart
    K->>AG: pod deleted or namespace unlabelled
    AG->>POD: detach and unpin
```

The program is attached whenever `--enable-ztunnel` is on. Rollout order:
upgrade Cilium first, then turn on ztunnel preserve-port. The reverse order
breaks allowed enrolled traffic until both are on.

#### Enrollment in ipcache

Each `cilium_ipcache_v2` entry has a `meshed` flag, set for the IPs of all
enrolled pods across all nodes. Each node's agent sets it in its own ipcache.

```mermaid
flowchart LR
    NS["Namespace label<br/>io.cilium/mtls-enabled=true"] -- "watched by" --> T["ztunnel enrolled-namespace table"]
    T -- "start: full set<br/>then: on change" --> IPC[("cilium_ipcache_v2<br/>meshed flag")]
    IPC -- "source IP lookup" --> P["cil_ztunnel_inpod_steer<br/>(SYN only)"]
```

Writes are event-driven; there is no periodic resync.

- **Source:** the ztunnel enrolled-namespace table, from the namespace label.
  The ipcache knows each pod IP's namespace, so it flags enrolled pod IPs on
  every node, local or remote.
- **Agent start:** once the table is ready, flag every IP in an enrolled namespace.
- **Updates:** a namespace is labelled or unlabelled (its pod IPs are flagged or
  cleared), or a new pod IP in an enrolled namespace is added to the ipcache.
- **Agent stop:** flags are kept in the pinned ipcache, so steering works while
  the agent is down. The next start sets them again.

The program reads the ipcache on each SYN: source IP lookup in
`cilium_ipcache_v2`. Meshed: hand off to ztunnel. Otherwise: pass unchanged.
This is independent of ztunnel's enroll event, which attaches the program and
adds the iptables rule.

## Proposal 2: ztunnel accepting HBONE on 15006 and decrypting

Only ztunnel changes; no Cilium changes are required.

1. **ztunnel (source):** preserve the destination port, as in the first
   proposal.
2. **ztunnel (destination):** the in-pod redirect already sends the encrypted
   connection to 15006. If the source IP is a known HBONE workload, ztunnel
   serves it as HBONE (mTLS and CONNECT) instead of plaintext. Prototype flag:
   `ACCEPT_HBONE_ON_DEST_PORT=true`.

Policy is enforced on the real port by the existing datapath.

Control plane (existing): ztunnel learns which source IPs are HBONE workloads.

```mermaid
sequenceDiagram
    participant K as Namespace io.cilium/mtls-enabled=true
    participant C as cilium-agent
    participant R as pod-b netns
    participant ZB as pod-b ztunnel
    K->>C: enrolled-namespace table
    C->>R: iptables: redirect inbound TCP (except 15008) to 15006
    C->>ZB: ZDS: pod-b netns, ztunnel opens its listeners there
    C->>ZB: xDS: workloads in enrolled namespaces (IP, identity, protocol HBONE)
    Note over ZB: workload store keyed by IP
```

Datapath, ingress on pod-b's node, for a connection to pod-b:8081:

```mermaid
flowchart TD
    S["SYN to pod-b:8081"] --> P{"Destination node policy on 8081"}
    P -- deny --> D["Drop"]
    P -- allow --> R["pod-b iptables REDIRECT to 15006"]
    R --> Q{"ztunnel 15006: source IP is a known<br/>HBONE workload, not pod-b itself?"}
    Q -- "yes (new)" --> H["mTLS + CONNECT, then plaintext to app :8081"]
    Q -- "no (as today)" --> T["Plaintext to app :8081"]
```

- **Pros:** no Cilium modifications, no in-pod bpf program.
- **Cons:** touches existing ztunnel code, and changes the behavior of the
  existing plaintext 15006 port.

## Impacts / Key Questions

### Impact: Linux 5.7+

`bpf_sk_assign` at tc ingress needs 5.7. ztunnel's listener uses SO_REUSEPORT
by default (`INPOD_PORT_REUSE`), which `bpf_sk_assign` accepts only from 6.6,
so older kernels need `INPOD_PORT_REUSE=false`. Below 6.6 with the default,
the steer fails closed and enrolled allowed connections are dropped. tcx needs
6.6; on older kernels the agent falls back to legacy tc.

### Impact: BPF inside pod network namespaces

This is new for Cilium: one tc attachment per enrolled pod. Cleanup on pod
delete, agent restart and endpoint ID reuse must be robust. Policy is still
decided on the host, so tampering inside the pod (for example with NET_ADMIN)
should only break that pod's own inbound mTLS, not bypass policy.

There is already precedent for adding iptables rules to the pod/modifying
the pod netns when ztunnel is enabled (ex: marking the connection to know if it
has been handled by ztunnel, redirecting outbound traffic to ztunnel etc.).

### Impact: Trust in the source ztunnel

Policy trusts that the outer port matches the port inside the CONNECT request.
A compromised ztunnel already sees plaintext today. The receiving ztunnel
could reject a mismatch as defense in depth.

### Impact: Performance

Only SYNs do map and socket lookups; other packets pass after a flag check.

HBONE connection reuse changes with preserve-port, for both proposals.
ztunnel pools HBONE connections by destination address including port, so
today all streams from pod-a to pod-b share one connection to
`<pod-b>:15008`. With preserve-port, each destination port gets its own
connection. Streams to the same port still share one.

Before (one HBONE connection to 15008):

```mermaid
flowchart LR
    A["pod-a ztunnel"] -- "HBONE to pod-b:15008<br/>streams for :8080 and :8081" --> B["pod-b ztunnel"]
```

After (one HBONE connection per destination port):

```mermaid
flowchart LR
    A["pod-a ztunnel"] -- "HBONE to pod-b:8080" --> B["pod-b ztunnel"]
    A -- "HBONE to pod-b:8081" --> B
```

Workloads that reach many ports on the same pod open more TLS handshakes and
connections.

### Impact: Failure behavior

Expected behavior with both changes on unless stated. "Enrolled" means the
pod's namespace is labelled and ztunnel captures its traffic.

| Scenario | Expected behavior |
|---|---|
| **Agent and ztunnel** | |
| cilium-agent down: existing connections | Traffic continues as normal; the program and ipcache stay in place. Once ztunnel restarts (it depends on the agent's ZDS socket, same as today), enrolled traffic fails until the agent returns |
| cilium-agent down: new connection between enrolled pods | Allowed and denied as before cilium-agent went down, using the last policy and ipcache. Fails once ztunnel restarts, as above |
| cilium-agent down: CNP created | Not enforced on that node until the agent returns, same as today |
| cilium-agent down: new pod on that node | Does not start until the agent returns (CNI needs the agent), so no pod runs unsteered |
| cilium-agent down: new enrolled pod on another node | This node's ipcache is stale; its SYNs should not be handed off and should fail until the agent returns |
| cilium-agent restart | Attachments updated in place (tcx links kept, legacy tc filters re-pointed). No pod restart; existing and new connections continue as normal and policy holds throughout |
| Deny CNP added while connections are open | Existing connections on the denied port are cut, including established mTLS sessions: packets from the client are dropped on the real port while replies from the server still pass. New connections are dropped. Plaintext connections stall and resume if the deny is removed; encrypted ones are closed by ztunnel and must reconnect |
| ztunnel down or restarting | Fails closed: inbound enrolled SYNs are dropped and outbound from enrolled pods is refused, same as today, until ztunnel is back. In-flight enrolled connections through that ztunnel are closed. Denied traffic stays denied |
| Program attach fails at enroll | Enrollment fails and the pod is not handed to ztunnel; the agent logs the error and counts it in the `steering_failed` enrollment-failure metric. Its in-pod rules are already in place, so its traffic fails closed (inbound reset, outbound refused). Other pods in the namespace still enroll, though one may wait for a retry if the failing pod is handled first. Retried with backoff (up to 60s), so the pod enrolls once the cause is fixed |
| **Kernel** (`INPOD_PORT_REUSE` is an env var on the ztunnel DaemonSet container, default `true`) | |
| Below 5.7 | Agent should fail to start with ztunnel enabled (program cannot load). Not supported. |
| 5.7 to 6.5, ztunnel `INPOD_PORT_REUSE=true` (default) | Handoff fails closed: allowed enrolled connections to pods on that node are dropped. Denies and non-enrolled traffic are unaffected |
| 5.7 to 6.5, ztunnel `INPOD_PORT_REUSE=false` | Works. Legacy tc is used even if tcx is enabled |
| 6.6 and later | Works with either ztunnel `INPOD_PORT_REUSE` setting; tcx when enabled |
| Mixed kernels in one cluster | Only connections to enrolled pods on nodes that fail the rows above are affected; connections from those pods still work. Hubble shows the failed SYNs as allowed and forwarded, since the drop happens in the pod |
| netkit | Not supported; attach should fail, so enrollment should fail as above |
| **Migration and rollback** | |
| Non-enrolled pod to enrolled pod | Source is not enrolled, so the SYN passes unchanged to ztunnel's plaintext inbound redirect. Policy applies on the real port, same as today |
| Enrolled pod to non-enrolled pod | ztunnel sends plaintext to the real port. Policy applies on the real port, same as today |
| Namespace being enrolled | Until the pod is enrolled and its IP is marked meshed in every node's ipcache, some connections should fail and be retried. Today a similar window exists for not-yet-enrolled destinations |
| Namespace unenrolled | Program, in-pod rules and listener removed; traffic is plaintext on the real port with policy enforced. No connections fail during the change and denies hold |
| Cilium upgraded, ztunnel preserve-port off | Same as today: the outer port is 15008, so deny rules on the app port are bypassed for encrypted traffic, and allow-lists that do not include 15008 drop it (fails closed). Turning preserve-port on takes effect when ztunnel restarts; no agent restart is needed |
| ztunnel preserve-port on, Cilium not yet upgraded on the destination node | Denies enforced, but allowed enrolled connections to those pods fail: the encrypted SYN hits the plaintext redirect |
| Mixed ztunnel versions during rollout | Connections from ztunnels without preserve-port use 15008, as in the preserve-port-off row: denies on the app port are bypassed, and if port 15008 is not allowed, we drop. Connections from updated ztunnels are enforced on the real port, including to nodes whose ztunnel is not yet updated |
| Rollback | Turn off ztunnel preserve-port first, then downgrade Cilium or disable ztunnel. On start with ztunnel disabled, the agent removes the program (tcx links and legacy tc filters) and its iptables ACCEPT rule from enrolled pods |

### Alternatives considered

With preserve-port, the encrypted SYN reaches the destination pod addressed to
the app port, not 15008. The handoff is whatever delivers that connection to
ztunnel's 15008 listener after ingress policy, instead of the app or ztunnel's
plaintext redirect (15006), while replies still match the client's connection.

Options considered, each paired with ztunnel preserve-port:

| Option | Handoff | Main concern |
|---|---|---|
| Preserve-port only | none | Allowed enrolled traffic breaks |
| DSCP + REDIRECT | BPF sets DSCP, in-pod iptables REDIRECT | Agent restart race; DSCP as a signal |
| A' | CT bit + DSCP + in-pod TPROXY | Changes `bpf_lxc` and CT state |
| D | `bpf_lxc` DNAT to 15008 + reply map | Reverse NAT state to manage |
| E | BPF match in iptables + TPROXY | Runs BPF from iptables (new for Cilium) |
| **F (this CFP)** | tc + `bpf_sk_assign` in pod | Linux 5.7+; BPF in pod netns |

## Open Questions

* Below 6.6, how should Cilium and ztunnel agree on `INPOD_PORT_REUSE=false`?

## Future Milestones

* Final ztunnel setting name and kernel feature probe
* Unit, privileged BPF and connectivity tests in CI


