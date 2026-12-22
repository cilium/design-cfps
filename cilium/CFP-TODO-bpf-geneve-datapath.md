# CFP-XXXXX: Native eBPF Geneve Datapath

**SIG:** SIG-Datapath ([View all current SIGs](https://docs.cilium.io/en/stable/community/community/#all-sigs))

**Begin Design Discussion:** 2026-10-01

**Cilium Release:** 1.21

**Authors:** Kevin Wang <kevixw@gmail.com>

**Status:** Draft

**Related Issue:** https://github.com/cilium/cilium/issues/XXXXX

**Proof Of Concept:** https://github.com/ql-owo-lp/cilium/tree/google-geneve-datapath

## Summary

Allow Cilium to encapsulate and decapsulate Geneve overlay traffic directly in
its TC eBPF programs instead of traversing the kernel `cilium_geneve` virtual
device and host IP/UDP stack on every packet, while keeping `cilium_geneve` as
a lossless fallback for packets the native path does not handle.

## Motivation

In tunnel routing mode with `tunnelProtocol=geneve`, Cilium currently creates a
single kernel `cilium_geneve` device in `collect_md` (external metadata) mode
and attaches `cil_to_overlay` and `cil_from_overlay` (`bpf_overlay.c`) to it.
While `collect_md` avoids creating one netdev per peer, every overlay packet
still pays for traversing the virtual tunnel device and the host network stack:

```mermaid
flowchart LR
    subgraph Costs["Per-packet overhead of the kernel cilium_geneve path"]
        direction TB
        C1["1. Egress: second netdev TX pass<br/>bpf_redirect(cilium_geneve) -> dev_queue_xmit(cilium_geneve) -> geneve_xmit()<br/>-> ip_local_out() (netfilter LOCAL_OUT/POST_ROUTING) -> dev_queue_xmit(eth0)"]
        C2["2. Ingress: outer packet climbs host IP/UDP stack<br/>ip_rcv() (PRE_ROUTING) -> ip_local_deliver() (LOCAL_IN)<br/>-> UDP socket lookup -> geneve_udp_encap_recv()"]
        C3["3. Ingress: per-packet heap allocation<br/>metadata_dst_alloc(GFP_ATOMIC) on every packet,<br/>freed asynchronously via RCU callback"]
        C4["4. Ingress: second NAPI receive pass<br/>gro_cells backlog -> gro_cell_poll() -> netif_receive_skb(cilium_geneve)"]
        C1 --> C2 --> C3 --> C4
    end
```

1. **Egress: a second transmit pass and outer netfilter traversal.** Pod and
   host programs populate tunnel metadata with `bpf_skb_set_tunnel_key()` /
   `bpf_skb_set_tunnel_opt()` and redirect to `cilium_geneve`. The packet runs
   through `dev_queue_xmit()` on `cilium_geneve`, enters the Geneve driver to
   push outer headers, traverses `ip_local_out()` (including netfilter
   `LOCAL_OUT` and `POST_ROUTING` and outer UDP conntrack when loaded), and only
   then reaches `dev_queue_xmit()` on the underlay device (`eth0`).
2. **Ingress: outer IP/UDP stack traversal.** Every incoming Geneve packet is
   processed as a local UDP datagram on the host (`ip_rcv`, netfilter
   `PRE_ROUTING` and `LOCAL_IN`, and UDP socket lookup) before reaching the
   Geneve driver.
3. **Ingress: per-packet heap allocation and `call_rcu_hurry()` storm.** Because
   a `collect_md` device has no fixed tunnel key, `geneve_rx()` (`ip_tun_rx_dst()`
   / `ipv6_tun_rx_dst()`) allocates a private `struct metadata_dst` with
   `kmalloc(..., GFP_ATOMIC)` for every received packet (including incoming TCP
   ACKs on a sender) and unconditionally defers destruction via
   `call_rcu_hurry()` when the `sk_buff` is consumed, driving a 20x–50x RCU
   `softirq` storm.
4. **Ingress: a second NAPI pass through `gro_cells`.** After decapsulation, the
   Geneve driver queues the packet on the per-CPU `gro_cells` backlog and
   schedules NAPI to inject the packet a second time on `cilium_geneve`, where
   `cil_from_overlay` finally runs.

Meanwhile, `bpf_skb_adjust_room()` and `bpf_fib_lookup()` already allow TC eBPF
programs to push and strip outer Ethernet/IP/UDP/Geneve headers and resolve
direct to the underlay device on egress and straight into the overlay ingress logic on
ingress. (See [Can upstream Linux kernel optimizations replace this CFP?](#key-question-can-upstream-linux-kernel-optimizations-replace-this-cfp)
for root-cause profiling and A/B benchmarks of a 5-commit split upstream series on Linux
`7.4.0-rc6` `net-next`.)

## Goals

* Perform Geneve encapsulation and decapsulation in Cilium's TC eBPF programs
  for pod, host, and NodePort traffic while reusing the existing `bpf_overlay`
  egress and ingress pipelines (policy, NAT, DSR, ClusterMesh, Egress Gateway,
  and Hubble tracing).
* Maintain wire compatibility with `cilium_geneve` in the default `eth` inner
  mode (`bpf.geneve.innerProtocol=eth`), allowing node-by-node rollout and
  rollback in mixed clusters.
* Never drop a packet that the kernel path would deliver: any packet the native
  path cannot handle before modifying the `sk_buff` falls back to
  `cilium_geneve`.
* Zero impact when disabled (the default).
* Support an optional `ip` inner mode (`bpf.geneve.innerProtocol=ip`) that omits
  the 14-byte inner Ethernet header on homogeneous clusters, increasing pod
  route MTU by 14 bytes.

## Non-Goals

* Removing `cilium_geneve`. The kernel device stays configured to handle
  fallback packets, overlay multicast, non-IP inner frames (such as VTEP ARP),
  `eth`-mode GRO aggregates when `BPF_F_ADJ_ROOM_DECAP_L4_UDP` is unavailable,
  and Geneve packets decrypted on `cilium_wg0`.
* VXLAN or XDP decapsulation in this proposal (both are natural follow-ups; see
  [Future Milestones](#future-milestones)).
* Changing default behavior (`bpf.geneve.enabled` defaults to `false`).

## Proposal

*This design is accompanied by a
[proof of concept](https://github.com/ql-owo-lp/cilium/tree/google-geneve-datapath)
implementing the native eBPF Geneve datapath and benchmark script.*

### Overview

```mermaid
flowchart TD
    subgraph Egress["Egress (Pod / Host / NodePort -> Underlay)"]
        direction TB
        E1["bpf_lxc / bpf_host / bpf_overlay<br/>Stage tunnel metadata (VNI, dst IP, DSR option) in per-CPU map"]
        E2["Cross-object tail call into bpf_overlay<br/>Run shared to-overlay pipeline (identity mark, NAT, DSR RevDNAT)"]
        E3["Per-packet bpf_fib_lookup() with outer 5-tuple & per-segment length"]
        E4["bpf_skb_adjust_room() + write outer Eth/IP/UDP/Geneve headers<br/>Redirect directly to underlay device (eth0)"]
        EF["Fallback: populate kernel tunnel metadata & redirect to cilium_geneve"]
        E1 --> E2 --> E3
        E3 -- "FIB SUCCESS / NO_NEIGH" --> E4
        E3 -- "FRAG_NEEDED / other FIB error / pre-mod error" --> EF
    end

    subgraph Ingress["Ingress (Underlay eth0 -> bpf_overlay)"]
        direction TB
        I1["eth0 TC ingress (cil_from_netdev)<br/>Match unicast Geneve data packet addressed to local node"]
        I2["Enforce outer Host Firewall policy (if enabled)<br/>Validate outer IP/UDP/Geneve headers & TLVs (up to 63 options)<br/>Stage metadata in per-CPU map & strip outer headers via bpf_skb_adjust_room()"]
        I3["Cross-object tail call into bpf_overlay<br/>Run shared from-overlay pipeline"]
        IK["Pass to host stack -> cilium_geneve -> cil_from_overlay"]
        I1 -- "Native ingress eligible" --> I2 --> I3
        I1 -- "Fragments, IP opts, OAM, ARP, or eth GRO (without DECAP_L4_UDP)" --> IK
    end
```

### Configuration

The feature is controlled by two Helm values (and corresponding `cilium-agent`
flags):

* `bpf.geneve.enabled` (`--enable-bpf-geneve`, default `false`): enables the
  native eBPF Geneve datapath when `routingMode=tunnel` and
  `tunnelProtocol=geneve`.
* `bpf.geneve.innerProtocol` (`--geneve-inner-protocol`, default `eth`):
  * `eth`: encapsulates the inner Ethernet frame (`ETH_P_TEB`, `0x6558`),
    matching `cilium_geneve` on the wire.
  * `ip`: encapsulates the inner IPv4 or IPv6 packet directly (`ETH_P_IP` /
    `ETH_P_IPV6`) without an inner Ethernet header, saving 14 bytes per packet.

At startup, the agent probes the running kernel for the required
`bpf_skb_adjust_room()` flags (`BPF_F_ADJ_ROOM_ENCAP_L2_ETH` on Linux $\ge 5.13$,
`BPF_F_ADJ_ROOM_DECAP_L3_IPV4/6` on Linux $\ge 6.3$ when pod and underlay IP
families differ, and `BPF_F_ADJ_ROOM_DECAP_L4_UDP` from `bpf-next` commits
`3a39c214fd2c` and `ec20dee2f2c4` when `ip` mode is selected) and refuses to
start with a clear error if they are unavailable. The `DECAP_L4_UDP` probe runs
whenever `bpf.geneve.enabled=true` and exports `HAVE_DECAP_L4_UDP` (`1` or `0`):
when available, **both** `eth` and `ip` modes clear outer UDP tunnel GSO state
and `skb->encapsulation` natively (`eth` mode falls GRO aggregates back to
`cilium_geneve` only when `BPF_F_ADJ_ROOM_DECAP_L4_UDP` is unsupported).

### Egress Path

1. **Staging metadata and entering the `bpf_overlay` pipeline:** When a TC
   program (`bpf_lxc`, `bpf_host`, or `bpf_overlay`) encapsulates a packet, it
   writes the tunnel VNI, remote endpoint IP, and optional Geneve DSR option into
   a per-CPU metadata map (`cilium_geneve_meta`) and tail-calls into
   `bpf_overlay` via a shared program array (`cilium_calls_bpf_overlay`).
2. **Reusing `to-overlay` logic:** `bpf_overlay` marks the packet with
   `MARK_MAGIC_OVERLAY` and the source identity, and runs the existing overlay
   egress NAT, ClusterMesh, and DSR reverse-DNAT logic. Bandwidth Manager (EDT)
   departure scheduling is deferred to `cil_to_netdev` on the physical underlay
   device so that `skb->tstamp` and `queue_mapping` are not cleared across the
   redirect from the pod veth.
3. **Per-packet FIB lookup and header push:** At the end of the `to-overlay`
   pipeline, `bpf_overlay` computes the outer UDP source port (using the same
   hash formula and `--tunnel-source-port-range` as the kernel's
   `udp_flow_src_port()`), calculates the encapsulated wire length of a single
   segment, and calls `bpf_fib_lookup()`. On `SUCCESS` or `NO_NEIGH`, it grows
   the packet headroom with `bpf_skb_adjust_room()`, writes the outer Ethernet,
   IPv4/IPv6, UDP, and Geneve headers (plus any staged TLV options), and
   redirects directly to the underlay interface via `bpf_redirect()` or
   `bpf_redirect_neigh()`.

### Ingress Path

1. **Intercept on the underlay device:** On TC ingress of the underlay device
   (`cil_from_netdev` in `bpf_host`), after emitting `TRACE_FROM_NETWORK` for
   the outer packet, Cilium checks whether the frame is a unicast IPv4/IPv6 UDP
   packet to `tunnel-port` addressed to a local node IP, with a version-0
   non-OAM Geneve header carrying an enabled inner IP family (`ETH_P_TEB` with
   inner IPv4/IPv6, or direct `ETH_P_IP` / `ETH_P_IPV6`).
2. **Host Firewall and header validation:** Matching packets tail-call the
   Geneve decapsulation handler, which first runs the ingress Host Firewall
   policy on the outer packet (when enabled), validates the outer IP, UDP, and
   Geneve headers and up to 63 TLV options (rejecting unknown critical options
   per RFC 8926 §3.5), and saves the VNI, outer addresses, and TLV options in
   the per-CPU metadata map.
3. **Header strip and hand-off to `bpf_overlay`:** The handler strips the outer
   headers with `bpf_skb_adjust_room()`, applies RFC 6040 ECN decapsulation,
   decrements `csum_level` so outer UDP checksum offload is not mistaken for
   inner L4 verification, resets `queue_mapping`, pops any VID-0 priority tag,
   and tail-calls into `bpf_overlay` via `cilium_calls_bpf_overlay` to run the
   existing `from-overlay` pipeline.

### Kernel-Device Fallback

`cilium_geneve` remains configured with `cil_from_overlay` and `cil_to_overlay`
attached and handles every packet the native path declines:

* **Ingress pass-through:** Outer IP fragments, packets with IPv4 options or
  IPv6 extension headers, Geneve OAM control frames, non-IP inner payloads (such
  as VTEP ARP), frames not addressed to the host, packets decrypted on
  `cilium_wg0`, and `eth`-mode GRO aggregates when `BPF_F_ADJ_ROOM_DECAP_L4_UDP`
  is unsupported are passed to the host stack and decapsulated by `cilium_geneve`
  as today.
* **Egress fallback:** If `bpf_fib_lookup()` returns `FRAG_NEEDED` (for example,
  when a packet exceeds the underlay route MTU or a learned PMTU exception) or
  any status other than `SUCCESS` / `NO_NEIGH`, if no outer source IP is
  available, or if `bpf_skb_adjust_room()` fails before modifying the packet,
  the egress handler populates the kernel tunnel metadata via
  `bpf_skb_set_tunnel_key()` / `bpf_skb_set_tunnel_opt()`, sets a fallback
  marker in `tc_index` so `cil_to_overlay` does not re-run the `to-overlay`
  pipeline a second time, and redirects the unmodified packet to
  `cilium_geneve`.

### Wire Format and MTU

In `eth` mode, the native path matches the wire format of `cilium_geneve`:

| Field | Kernel `cilium_geneve` | Native BPF (`eth` mode) | Native BPF (`ip` mode) |
| --- | --- | --- | --- |
| Geneve `protocol_type` & inner L2 | `ETH_P_TEB` (`0x6558`) + 14B Ethernet header | `ETH_P_TEB` (`0x6558`) + 14B Ethernet header | `ETH_P_IP` (`0x0800`) or `ETH_P_IPV6` (`0x86DD`), no inner Ethernet header |
| Pod route MTU (on 1500B underlay) | `1450B` (IPv4) / `1430B` (IPv6) | `1450B` (IPv4) / `1430B` (IPv6) | `1464B` (IPv4) / `1444B` (IPv6) |
| Outer IPv4 `DF` bit | `0` | `0` (oversized packets fall back to `cilium_geneve` for fragmentation) | `1` (`IP_DF`; path MTU between nodes must be $\ge$ underlay device MTU) |
| Outer IPv4 ID | Per-tuple `ip_idents[]` / `0` on `DF=1` | Random per packet (`get_prandom_u32()`) | `0` per RFC 6864 §4 (`DF=1` atomic datagrams) |
| Outer UDP source port | `udp_flow_src_port()` over `skb_get_hash()` | Same formula over `get_hash_recalc()` within `--tunnel-source-port-range` | Same |
| Outer TTL / ECN | TTL `64`, DSCP `0`, RFC 6040 ECN encap/decap | Same | Same |
| Outer UDP checksum | `0` (IPv4), non-zero (IPv6) | `0` (IPv4 and IPv6, per RFC 8926 §3.3 / RFC 6935) | `0` (IPv4 and IPv6) |
| Critical TLV validation (RFC 8926 §3.5) | Accepts unknown critical TLVs | Drops unknown critical TLVs (`DROP_GENEVE_OPT_INVALID`) | Drops unknown critical TLVs (`DROP_GENEVE_OPT_INVALID`) |

### Interactions with Other Features and Observability

* **WireGuard & IPsec:** Egress overlay packets retain `MARK_MAGIC_OVERLAY` when
  redirected to the underlay device, so `cil_to_netdev` redirects them into
  `cilium_wg0` or XFRM encryption exactly as on the kernel path. On ingress,
  IPsec-decrypted packets recirculate through `cil_from_netdev` and are
  decapsulated natively, while WireGuard-decrypted packets on `cilium_wg0` are
  decapsulated by `cilium_geneve`.
* **L7 Proxy, Legacy Host Routing, and `rp_filter`:** Natively decapsulated
  packets that are passed to the host stack enter on the underlay device rather
  than `cilium_geneve`. Because the return route for pod IPs points to
  `cilium_host`, strict reverse-path filtering (`rp_filter=1`) on the underlay
  device would reject them; the agent therefore relaxes `rp_filter` from `1`
  (strict) to `2` (loose) on native devices when `bpf.geneve.enabled=true`
  (leaving `0` and `2` unchanged, following the existing ENI routing precedent).
* **Observability:** Native egress and ingress emit the same `TRACE_TO_OVERLAY`
  and `TRACE_FROM_OVERLAY` Hubble events (reporting `cilium_geneve`'s ifindex)
  as the kernel path, add three drop reasons (`DROP_GENEVE_HDR_INVALID`,
  `DROP_GENEVE_OPT_INVALID`, `DROP_GENEVE_ENCAP_FAILED`), and register the new
  BPF maps in `cilium-bugtool`.

### Performance Evaluation

[`contrib/scripts/benchmark-geneve-bpf.sh`](https://github.com/ql-owo-lp/cilium/blob/google-geneve-datapath/contrib/scripts/benchmark-geneve-bpf.sh)
is a cluster-agnostic benchmark script included in the PoC branch that compares
**Kernel Geneve (Baseline)** (`enable-bpf-geneve=false`), **BPF Geneve (`eth`)**
(`enable-bpf-geneve=true`, `geneve-inner-protocol=eth`), and **BPF Geneve
(`ip`)** (`enable-bpf-geneve=true`, `geneve-inner-protocol=ip`) on any
multi-node Kubernetes cluster. Modes are switched strictly by patching
`cilium-config` against the same Cilium image and rotating mode order across
iterations (`n = 5` iterations, `5 s` per `iperf3` run).

#### Testbed (4-Node Cluster on GCE VMs)

* **Nodes:** 4 $\times$ GCE `n2-standard-4` VMs in `us-central1-a` (1
  control-plane + 3 workers), 4 vCPUs and 16 GiB RAM per VM, Intel Xeon @
  2.80 GHz, Ubuntu 22.04.1 LTS, Linux `6.8.0-138-generic`.
* **Network:** GCE VPC IPv4 underlay, `ens4` (`virtio_net`, 4 TX / 4 RX queues),
  MTU `1460` (pod route MTU `1410` in Kernel and `eth` modes, `1424` in `ip`
  mode), 10 Gbit/s per-VM egress cap.
* **Cilium config:** `routing-mode=tunnel`, `tunnel-protocol=geneve`,
  `kube-proxy-replacement=true`, `enable-ipv4=true`. Cross-node client pod on
  `worker-0`, server and same-node client pods on `worker-1`, `NodePort`
  forwarder on `worker-2`.

#### Results — 4-Node GCE VMs (`n = 5` Iterations, Mean $\pm$ Sample SD)

| Workload / metric | Unit | Better | Kernel Geneve (Baseline) | BPF Geneve (`eth`) | BPF Geneve (`ip`) | BPF Geneve (`eth`) vs Kernel | BPF Geneve (`ip`) vs Kernel | BPF Geneve (`ip`) vs BPF Geneve (`eth`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TCP (same node, no tunnel), 4 streams | Gbit/s | higher | `52.83 ± 4.18` | `53.41 ± 4.86` | `52.60 ± 2.43` | `+1.1 %` | `-0.4 %` | `-1.5 %` |
| TCP, 1 stream | Gbit/s | higher | `6.17 ± 0.39` | `6.28 ± 0.60` | `6.60 ± 0.47` | `+1.9 %` | `+7.1 %` | `+5.1 %` |
| TCP, 4 streams | Gbit/s | higher | `8.70 ± 0.08` | `7.84 ± 1.03` | `8.71 ± 0.21` | `-9.9 %` | `+0.2 %` | `+11.1 %` |
| TCP, 8 streams | Gbit/s | higher | `8.79 ± 0.03` | `8.31 ± 1.12` | `8.89 ± 0.06` | `-5.5 %` | `+1.1 %` | `+7.0 %` |
| TCP, 8 streams: combined node `softirq` CPU (client+server) | % of one CPU | lower | `202.5 ± 3.9` | `152.8 ± 24.5` | `152.9 ± 7.6` | `-24.5 %` | `-24.5 %` | `+0.1 %` |
| TCP, 8 streams: throughput per `softirq` CPU | Gbit/s per CPU | higher | `4.34 ± 0.09` | `5.46 ± 0.32` | `5.82 ± 0.25` | `+25.8 %` | `+34.1 %` | `+6.6 %` |
| TCP, bidirectional, 4 streams (sum) | Gbit/s | higher | `15.34 ± 0.68` | `14.27 ± 1.18` | `15.43 ± 1.00` | `-7.0 %` | `+0.6 %` | `+8.2 %` |
| TCP, 128-byte writes, `TCP_NODELAY`, 4 streams | Gbit/s | higher | `1.761 ± 0.056` | `1.780 ± 0.089` | `1.902 ± 0.054` | `+1.1 %` | `+8.0 %` | `+6.9 %` |
| TCP via `ClusterIP` service, 4 streams | Gbit/s | higher | `8.35 ± 0.80` | `8.78 ± 0.04` | `8.83 ± 0.08` | `+5.1 %` | `+5.7 %` | `+0.6 %` |
| TCP via `NodePort` of another node, 4 streams | Gbit/s | higher | `6.91 ± 1.89` | `7.97 ± 1.11` | `7.32 ± 2.08` | `+15.2 %` | `+5.8 %` | `-8.2 %` |
| TCP at fixed `4 x 2.5 Gbit/s`: combined node `softirq` CPU | % of one CPU | lower | `186.9 ± 12.6` | `138.2 ± 23.6` | `151.5 ± 9.8` | `-26.1 %` | `-18.9 %` | `+9.6 %` |
| UDP 64 B at fixed `4 x 6.4 Mbit/s` (50 kpps): combined `softirq` CPU | % of one CPU | lower | `68.1 ± 49.7` | `63.1 ± 24.3` | `34.1 ± 22.0` | `-7.4 %` | `-50.0 %` | `-46.0 %` |
| UDP 64 B, unlimited, 4 streams: received | kpps | higher | `243.1 ± 70.4` | `432.6 ± 95.1` | `330.3 ± 145.3` | `+78.0 %` | `+35.9 %` | `-23.6 %` |
| UDP 64 B, unlimited, 4 streams: `iperf3` CPU per received datagram | µs | lower | `22.394 ± 6.325` | `13.830 ± 2.457` | `16.793 ± 6.671` | `-38.2 %` | `-25.0 %` | `+21.4 %` |
| UDP 512 B, unlimited, 4 streams: received | Gbit/s | higher | `1.09 ± 0.29` | `1.47 ± 0.43` | `1.81 ± 0.43` | `+35.6 %` | `+66.8 %` | `+23.0 %` |
| UDP 1380 B, unlimited, 4 streams: received | Gbit/s | higher | `2.52 ± 0.61` | `3.69 ± 1.44` | `4.38 ± 0.58` | `+46.4 %` | `+73.5 %` | `+18.5 %` |
| ICMP echo, 56-byte payload: mean / p99 RTT | ms | lower | `0.110` / `0.179` | `0.107` / `0.182` | `0.095` / `0.152` | `-3.3 %` / `+1.4 %` | `-14.0 %` / `-15.2 %` | `-11.1 %` / `-16.4 %` |
| ICMP echo, 1360-byte payload: mean / p99 RTT | ms | lower | `0.120` / `0.197` | `0.106` / `0.179` | `0.100` / `0.159` | `-11.4 %` / `-9.1 %` | `-16.5 %` / `-19.1 %` | `-5.7 %` / `-10.9 %` |

#### Discussion of Benchmark Results

1. **10 Gbit/s VM NIC cap on bulk TCP (`softirq` CPU savings vs. line-rate ceiling):**
   On 4-vCPU GCE VMs, the hypervisor enforces a 10 Gbit/s underlay egress cap,
   so multi-stream inner TCP goodput saturates around `8.75–8.90 Gbit/s` in all
   three modes (`8.79 Gbit/s` in Kernel Geneve vs. `8.89 Gbit/s` in BPF Geneve
   `ip`, where omitting the 14B inner Ethernet header yields `+1.0%` higher wire
   efficiency). Because bulk TCP throughput is pinned at the NIC cap, the
   datapath savings show up in **combined node `softirq` CPU**, which drops by
   **`-24.5%`** in both **BPF Geneve (`eth`)** and **BPF Geneve (`ip`)**
   (`152.8%` and `152.9%` vs. `202.5%` in Kernel Geneve), yielding **`+25.8%`
   (`eth`) and `+34.1%` (`ip`) more Gbit/s per `softirq` CPU**.
2. **Short-window (`5 s`) hypervisor policer variance in `eth`-mode bulk TCP:**
   In **BPF Geneve (`eth`)**, 4 of 5 iterations of 8-stream TCP achieved `8.81 ±
   0.06 Gbit/s` (matching the NIC cap), while one iteration (`6.31 Gbit/s`) hit
   a hypervisor token-bucket tail drop during initial slow-start that lowered the
   5-second mean (`8.31 ± 1.12 Gbit/s`).
3. **`eth`-mode GRO ingress vs. `ip`-mode native ingress:**
   On released kernels (`Linux 6.8`, which predates `BPF_F_ADJ_ROOM_DECAP_L4_UDP`),
   **BPF Geneve (`eth`)** leaves GRO-merged incoming TCP aggregates to
   `cilium_geneve` on ingress, whereas non-GRO workloads (`TCP_NODELAY`, UDP,
   ICMP) use the native path on both egress and ingress. On newer kernels with
   `BPF_F_ADJ_ROOM_DECAP_L4_UDP` support (`7.4.0-rc6`), **both** `eth` and `ip`
   modes decapsulate GRO aggregates natively (and `requirements.go` now enforces
   `BPF_F_ADJ_ROOM_DECAP_L4_UDP` at startup when `ip` mode is configured; the
   Linux `6.8` `ip`-mode column above was captured prior to enforcing that startup
   check).
4. **Packet-rate (UDP) and latency (ICMP) gains:**
   For workloads not bottlenecked by the 10 Gbit/s hypervisor cap or GRO,
   bypassing `cilium_geneve`, `metadata_dst` allocation, and `gro_cells` backlog
   queuing improves unlimited 64B UDP packet rate by **`+78.0%` (`eth`)** and
   **`+35.9%` (`ip`)**, 512B UDP throughput by **`+35.6%` (`eth`)** and
   **`+66.8%` (`ip`)**, 1380B UDP throughput by **`+46.4%` (`eth`)** and
   **`+73.5%` (`ip`)**, and 1360B ICMP mean RTT by **`-11.4%` (`eth`)** and
   **`-16.5%` (`ip`)**.

## Impacts / Key Questions

### Key Question: Can upstream Linux kernel optimizations replace this CFP?

To determine how much of `cilium_geneve`'s overhead comes from fixable kernel
implementation issues versus irreducible architectural costs, we profiled
`cilium_geneve` (`collect_md`) against Native TC-BPF Geneve on upstream Linux
`net-next` (**`7.4.0-rc6`**, commit `8bfefbc8a`) across two 8-vCPU GCE
`c3-standard-8` VMs (`gve`, 22 Gbit/s underlay line cap / ~20.6 Gbit/s TCP goodput,
MTU `1460`), implemented and verified a hardened 5-commit upstream series split
into 3 independent submissions (`net-next-collect-md-perf-v4`), and benchmarked
deployed production builds across cumulative ablation steps (`base` → `+P1` →
`+P1..3` → `+P1..4` → `+P1..5`) against Native BPF Geneve (`eth` with/without
`DECAP_L4_UDP` and `ip`, `n = 5` iterations per mode, disjoint physical-core IRQ
vs. app pinning, `16 MiB` socket buffers, synchronized in-VM `/proc/stat`,
`/proc/schedstat`, and `/proc/softirqs` sampling):

1. **Series 1 (Fast-Track, 3 commits): `DST_NORCU` + single Geneve IPv4 scrub + `ip_select_ident_segs()` (`+46/-14` lines):**
   * **Commit 1 (`net/core/dst.c`, `include/net/dst*.h`):** `ip_tun_rx_dst()` and
     `ipv6_tun_rx_dst()` allocate private RX `metadata_dst` structs that are never
     RCU-published and never use a `dst_cache`, yet `dst_release()` defers every
     free via `call_rcu_hurry()`. Tagging them `DST_NORCU` (checked only after
     `rcuref_put()` drops the final ref so non-final shared route releases never
     touch cache line 0) eliminates **`97.3%–98.8%`** of `RCU` softirqs (`3,320 → 90/s`
     on `200 kpps` UDP RX; `5,142 / 2,747 → 63 / 76/s` on 4-stream TCP), slashes
     4-stream TCP combined `softirq` CPU by **`-81.3%`** (`453.0% → 84.9%`, `4.5 →
     24.3 Gbit/s per softirq CPU` on Geneve; `404.6% → 100.1%` `-75.3%` on VXLAN),
     and cuts `200 kpps` RX kernel CPU by **`-21.8%`** (`17,592 → 13,760 ns/pkt`).
   * **Commit 2 (`drivers/net/geneve.c`):** Moves `skb_scrub_packet()` out of
     `geneve_build_skb()` into `geneve6_xmit_skb()` (matching VXLAN, since IPv4
     `iptunnel_xmit()` already scrubs once).
   * **Commit 3 (`net/ipv4/ip_tunnel_core.c`):** Switches `iptunnel_xmit()` to
     `ip_select_ident_segs()` (`iph->id = 0` on atomic `DF=1` outer datagrams per
     RFC 6864 §4, honoring `ip_mtu_locked()` and `skb_scrub_packet()`), cutting
     `DF=1` 64B UDP RX packet loss from **`16.0% → 0.0%`** (`815 → 956 kpps`,
     `+17.4%`) and TCP retransmits `2,855 → 1,349`.
2. **Series 2 (`net/ipv4/route.c`): Adaptive exponential per-CPU IP ID batching (`DF=0`):**
   Adds a 16-slot × 32B-aligned `local_trylock_t` per-CPU batch cache with
   same-jiffy expiry and exponential warm-up (`1 → 2 → 4 → 8 → 16 → 32`) that
   unlocks across `__ip_select_ident_slow()`, eliminating `__ip_select_ident()` from
   `perf` TX profiles (`1.09% → <0.3%`), preserving CVE-2019-10638 per-jiffy random
   perturbation, and keeping 256-peer thrash overhead within `-1.2%` on `dummy_sink`.
3. **Series 3 (`drivers/net/geneve.c`, `net/core/fib_rules.c`, `net/ipv4/route.c`, `include/net/*`): ECMP-, policy-, XFRM-, and redirect-safe 64-slot IPv4 route cache (`collect_md`):**
   Caches single-path IPv4 routes per CPU while bypassing `rt_multipath`,
   `ops->nr_sport_rules` (`ip rule iif lo sport`), outbound XFRM policy/state
   (`policy_count` / `policy_default` / `dst_xfrm`), uncached routes (`rt_uncached_list`),
   `RTCF_REDIRECTED`, and expiring `fnhe` routes. Eliminates `fib_table_lookup`
    wrappers (`2.58% → <0.3%` TX `cpu-clock`), boosts single-peer local 64B UDP
   TX **`1,188 → 1,287 kpps` (`+8.4%` `DF=0`)** (`+5.8%` at 16 peers, `+0.1%` at
   64 peers, `-1.2%` at 256 peers) and cross-VM 64B UDP P4 TX/RX to **`1,017 /
   1,005 kpps`** (`-11.6%` TX `sched_run_ns/pkt`), lifts 16B TLV `1350 B` UDP (`0`
   frags) **`8.00 → 10.25 Gbit/s` (`+28.1%`)**, and improves `DF=1` 64B UDP to
   **`1,021 / 1,020 kpps`** (`0.0%` loss, `+25.2%` RX).

*(We also tested bypassing `gro_cells` on RX via synchronous
`netif_receive_skb_core()`: it lowered single-flow `TCP_RR` RTT by `-10%` but
regressed 4-stream 64B UDP (`1,102 → 942 kpps`) by losing `ip_list_rcv` batching,
so it was dropped. Separately, pod `veth` devices default to `needed_headroom = 0`
and `net/core/rtnetlink.c` rejects `IFLA_HEADROOM` via `NLA_REJECT`, leaving `50 B`
headroom vs. `52 B` needed and costing `2.1%–2.5%` TX CPU in `pskb_expand_head()`
on **both** Kernel and Native BPF paths unless migrating pods to `netkit` with
`IFLA_NETKIT_HEADROOM` or upstreaming writable `veth` headroom.)*

| Configuration (`Linux 7.4.0-rc6`, `c3-standard-8`, `n = 5` medians) | `DF=0` UDP64 P1 TX/RX (`kpps`) | `DF=0` UDP64 P4 TX/RX (`kpps`, loss) | `DF=0` P4 TX/RX `sched_ns/pkt` | `ISO200k` RX `kns/pkt` | `ISO200k` RX `RCU`/s | `DF=0` TCP `Gbit/s` (`sirq%`, `Gbps/CPU`) | `DF=1` UDP64 P4 TX/RX (`kpps`) | `TCP_RR` / `UDP_RR` (`µs`) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Unmodified Kernel (`base`, clean)** | `358 / 358` | `969 / 960` (`1.1%`) | `4,459 / 4,336` | `17,592` | `3,320` | `20.44` (`453.0%`, `4.5`) | `970 / 815` (`16.0%`) | `54.0 / 52.0` |
| **Kernel `+P1` (`DST_NORCU`)** | `361 / 361` | `978 / 737` (`10.1%`) | `4,165 / 4,297` | **`13,760`** | **`90`** | `20.32` (**`84.9%`**, **`24.3`**) | `974 / 868` | `53.9 / 55.2` |
| **Kernel `+P1..3` (Series 1)** | `350 / 350` | `945 / 863` (`8.7%`) | `4,239 / 5,142` | **`13,463`** | **`83`** | `20.57` (`138.2%`, `14.4`) | **`957 / 956`** (`0.0%`) | `54.0 / 49.6` |
| **Kernel `+P1..4` (Series 1+2)** | `351 / 351` | `951 / 872` (`8.5%`) | `4,219 / 4,907` | `13,941` | `77` | `20.58` (`137.7%`, `14.8`) | `952 / 866` | `57.5 / 54.4` |
| **Patched Kernel (`+P1..5` full `v4`, clean)** | `366 / 365` | `1,017 / 1,005` (`1.0%`) | `3,941 / 3,926` | `14,659` | `85` | `20.44` (`116.8%`, `16.2`) | **`1,021 / 1,020`** (`0.0%`) | `56.2 / 53.4` |
| **Native BPF `eth` (GRO fallback, `DECAP_L4_UDP=0`)** | `440 / 440` | `1,197 / 1,197` (`0.0%`) | `3,344 / 3,355` | `13,213` | **`63`** | `20.56` (`127.9%`, `16.2`, `2,838` retx) | — | `51.8 / 52.1` |
| **Native BPF `eth` (`DECAP_L4_UDP=1`)** | **`445 / 445`** | **`1,200 / 1,200`** (`0.0%`) | **`3,340 / 3,340`** | `12,779` | `71` | `20.57` (`118.1%`, `17.1`, **`563` retx**) | — | **`51.6 / 48.8`** |
| **Native BPF `ip` (L3 `+14B` MTU)** | **`446 / 446`** | **`1,211 / 1,204`** (`0.4%`) | `3,337 / 4,211` | **`12,690`** | `90` | **`20.78`** (**`111.6%`**, `16.5`) | — | `51.7 / 52.3` |

*Supplementary workload deltas (`base` → `+P1..5` on `7.4.0-rc6`, `n = 5` medians):* `16B` TLV (`-l 1350`, `0` frags) UDP64 P4 TX `963 → 1,010 kpps`, `UDP1350` **`8.00 → 10.25 Gbit/s` (`+28.1%`)**, TCP `sirq%` `486.4% → 112.7%`; host `nf_conntrack` UDP64 P4 TX `887 → 922 kpps`, TCP `sirq%` `477.2% → 131.0%`; VXLAN (`+P1`) TCP `sirq%` `404.6% → 100.1%` (`-75.3%`).

#### Option 1: Rely solely on upstreaming the Linux kernel `collect_md` fixes

##### Pros
* Benefits all Linux `collect_md` tunnel drivers (Geneve, VXLAN, BareUDP, GRE)
  and eliminates the bulk TCP `softirq` gap once hosts run a patched kernel
  (`7.5+`, cutting TCP `sirq%` from `453.0%` down to `84.9%–116.8%`, matching
  Native BPF's `111.6%–127.9%`).
* Zero changes in Cilium's BPF datapath.

##### Cons
* Cannot eliminate **irreducible kernel stack costs**: outer host Netfilter /
  `nf_conntrack` (`PRE_ROUTING`, `LOCAL_IN`, `LOCAL_OUT`, `POST_ROUTING` — even
  `raw -j NOTRACK` still pays `nf_hook_slow` + rule evaluation, whereas Native
  BPF incurs `0 ns/pkt` outer conntrack delta), dual `net_device` TX/RX passes,
  UDP socket lookup, and `gro_cells` NAPI queuing. Even against the deployed full
  5-commit `7.4.0-rc6` patched kernel (`p12345`), Native BPF (`eth` / `ip`) still
  delivers **`+17.7%–19.1%` higher P4 UDP64 TX/RX PPS (`1,197–1,211` vs.
  `1,017 / 1,005 kpps`), `+20.2%–21.9%` higher single-core P1 TX PPS (`440–446`
  vs. `366 kpps`), `-15.1%` lower TX `sched_run_ns/pkt` (`3,337–3,344` vs.
  `3,941 ns`), and `-8%` lower RTT**, while `BPF eth` with `DECAP_L4_UDP=1` cuts
  4-stream TCP retransmits 5× (`2,838 → 563`) and lifts `1350B` UDP to `12.15 Gbit/s`.
* Multi-year adoption lag before Linux `7.5+` reaches enterprise LTS kernels
  (Ubuntu LTS, RHEL, COS).
* Cannot support L3 `ip` mode (`+14 B` pod route MTU) or future XDP
  decapsulation (since `collect_md` relies on `skb->_skb_refdst` and
  `ETH_P_TEB`).

#### Option 2: Upstream the 5-commit kernel fixes as 3 split `net-next` series AND implement the Native eBPF Geneve Datapath

##### Pros
* Eliminates the remaining host Netfilter, dual-`net_device`, and `gro_cells`
  overhead immediately on existing kernels ($\ge 5.13$), while unlocking L3 `ip`
  mode and future XDP decapsulation.
* Upstreaming the 3 kernel series in parallel (fast-tracking Series 1's
  `DST_NORCU` + single scrub + `ip_select_ident_segs()`, then Series 2 & 3)
  accelerates `cilium_geneve` fallback traffic (such as `eth`-mode GRO
  aggregates on `<7.x` kernels) and benefits clusters where `bpf.geneve.enabled`
  remains `false`.

##### Cons
* Maintains the opt-in TC eBPF Geneve fast path in Cilium alongside upstreaming
  the kernel patches.

#### Preference: Option 2

The two efforts are complementary: upstreaming `DST_NORCU`, single IPv4 scrub,
RFC 6864 / adaptive batched IP IDs, and the ECMP/XFRM/policy-safe `collect_md`
route cache to `netdev` closes the bulk TCP `softirq` gap for all kernel tunnel
users, while Native eBPF Geneve removes the remaining host-stack, Netfilter,
and small-packet PPS/latency costs and works on released LTS kernels today.

---

### Key Question: How should the native path reuse the `bpf_overlay` pipelines?

`cil_to_overlay` and `cil_from_overlay` contain overlay logic that must run on
every packet regardless of whether outer headers are handled by the kernel or by
eBPF (VNI-to-identity mapping, `MARK_MAGIC_OVERLAY`, ClusterMesh and NodePort
SNAT, Geneve DSR option handling, Egress Gateway, overlay policy, and Hubble
tracing).

#### Option 1: Duplicate the overlay logic inside `bpf_lxc` and `bpf_host`

##### Pros
* No cross-object tail calls or loader changes.

##### Cons
* High maintenance burden; any change to `bpf_overlay` must be kept in sync
  across multiple objects and increases verifier complexity in `bpf_lxc` and
  `bpf_host`.

#### Option 2: Encapsulate in `cil_to_overlay` on `cilium_geneve` and redirect to the underlay

##### Pros
* Avoids cross-object tail calls on egress.

##### Cons
* Egress still pays for a `dev_queue_xmit()` pass through `cilium_geneve`.
* Does not work for ingress: re-injecting into `cilium_geneve` ingress still
  incurs a backlog pass and would trigger `cil_from_overlay` a second time.

#### Option 3: Tail-call across objects into a shared program array owned by `bpf_overlay.o`

`bpf_overlay.o` exports a pinned `BPF_MAP_TYPE_PROG_ARRAY`
(`cilium_calls_bpf_overlay`) with entry points for the `from-overlay` and
`to-overlay` pipelines, and a 2-entry per-CPU array (`cilium_geneve_meta`) used
to pass the tunnel metadata across the tail call.

##### Pros
* Works for both egress and ingress with a single tail call and zero code
  duplication.
* Eliminates the `cilium_geneve` device pass in both directions.

##### Cons
* Requires small loader extensions so Cilium's collection loader can populate
  and retain tail-call maps beyond the per-object `cilium_calls` array.

#### Option 4: Use the datapath plugin dispatcher infrastructure (CFP-41634)

Wrap `cil_from_container`, `cil_from_host`, and `cil_from_netdev` using
CFP-41634's `freplace` dispatcher (`PRE` / `POST` hooks) so Geneve
decapsulation runs before `bpf_host` and `bpf_overlay` + encapsulation run in a
`POST` hook after `bpf_lxc` / `bpf_host` return `TC_ACT_REDIRECT`.

##### Pros
* A `POST`-style dispatcher captures the final verdict after arbitrary
  tail-call chains, avoiding explicit `geneve_overlay_egress_exit()` calls at
  tail-call exit sites (such as `bpf/lib/nodeport_egress.h`).

##### Cons
* **Leaked per-CPU `md_dst` on `POST` egress hijack:** Unmodified `bpf_lxc` /
  `bpf_host` calls `bpf_skb_set_tunnel_key()`, which executes
  `dst_hold(this_cpu_ptr(md_dst))` and attaches that shared per-CPU
  `metadata_dst` to `skb->_skb_refdst`. Neither `bpf_skb_adjust_room()` nor
  `__bpf_tx_skb()` calls `skb_dst_drop(skb)`, and no BPF helper can clear
  `skb->_skb_refdst`. Overriding the redirect to `eth0` in a `POST` hook leaves
  a stale `IP_TUNNEL_INFO_TX` `metadata_dst` reference attached into `eth0`'s
  qdisc/TX ring (causing cross-CPU refcount bouncing on TX completion and
  interfering with `eth0` egress / encryption).
* **No redirect target visibility or TX/RX tunnel-key distinction:** A `POST`
  hook only sees `TC_ACT_REDIRECT` (not the target `ifindex`), so it cannot
  safely distinguish a redirect to `cilium_geneve` from a redirect to a local
  pod `veth` or `eth0`; `bpf_skb_get_tunnel_key()` does not distinguish
  `IP_TUNNEL_INFO_TX` from `IP_TUNNEL_INFO_RX` (and swaps `local`/`remote` on
  TX metadata).
* **Ingress Host Firewall & observability ordering:** Decapsulating in a `PRE`
  hook on `cil_from_netdev` runs before `do_netdev()` emits outer
  `TRACE_FROM_NETWORK` and enforces outer Host Firewall policy; conversely, a
  BPF program cannot synthesize an `IP_TUNNEL_INFO_RX` `metadata_dst` for stock
  `cil_from_overlay`.
* **Non-tunnel overhead & `PROG_ARRAY` limits:** `freplace` dispatchers cannot
  instrument programs inside a `BPF_MAP_TYPE_PROG_ARRAY`, add trampoline
  overhead to every non-tunnel packet on `bpf_lxc` / `bpf_host`, and require
  `BPF_PROG_TYPE_EXT` + `bpf2bpf` tail-call JIT support on top of TC programs.

#### Preference: Option 3

Sharing `bpf_overlay`'s pipelines via a pinned program array keeps a single
source of truth for overlay processing while avoiding `cilium_geneve` traversal
on both egress and ingress, with zero `md_dst` leakage, preserved outer Host
Firewall ordering, and zero overhead on non-tunnel traffic.

---

### Key Question: Should the outer route be cached in BPF?

Neither the kernel `cilium_geneve` path nor the proposed native path caches the
outer route. On the kernel path, `bpf_skb_set_tunnel_key()` always sets
`IP_TUNNEL_NOCACHE_BIT` on the shared per-CPU `md_dst` (and `cil_to_overlay`
sets `skb->mark`), so `ip_tunnel_dst_cache_usable()` always returns `false` and
the Geneve driver performs a fresh route lookup on every packet.

#### Option 1: Cache outer routes/MACs in a BPF LRU map keyed by remote node IP

##### Pros
* Saves a `bpf_fib_lookup()` call per packet.

##### Cons
* Ignores the outer L4 source port hash, breaking ECMP multipath distribution.
* Risks blackholing traffic until TTL expiry when underlay routes or neighbor
  MACs change.
* Adds pinned maps and downgrade cleanup complexity.

#### Option 2: Call `bpf_fib_lookup()` per packet with the outer UDP 5-tuple

##### Pros
* Matches the kernel's per-packet ECMP hashing over the outer 5-tuple.
* Picks up route, neighbor, and PMTU changes immediately on the next packet.
* Checks the route MTU against each packet's (or GSO segment's) encapsulated
  length.

##### Cons
* Runs `bpf_fib_lookup()` once per packet (same as native routing mode and the
  kernel Geneve path).
* Without `BPF_FIB_LOOKUP_MARK` (Linux $\ge 6.10$), `bpf_fib_lookup()` does not
  pass `skb->mark`, so custom user `ip rule fwmark` rules matching the overlay
  mark are not evaluated.

#### Preference: Option 2

Per-packet `bpf_fib_lookup()` matches Cilium's existing native-routing path and
preserves ECMP hashing and immediate route/PMTU convergence.

---

### Key Question: What should happen to packets the native path cannot encapsulate?

On the kernel path, `cilium_geneve` leaves the outer IPv4 `DF` bit unset, so
packets that exceed the underlay route MTU are fragmented by `ip_fragment()`
rather than dropped.

#### Option 1: Drop with a Cilium drop reason or send ICMP Frag Needed

##### Pros
* Simpler egress path; no fallback into `cilium_geneve`.

##### Cons
* Breaks compatibility with workloads that rely on outer IPv4 fragmentation when
  pod packets exceed a reduced path MTU.

#### Option 2: Hand the unmodified packet to `cilium_geneve`

Before modifying the packet, if `bpf_fib_lookup()` returns `FRAG_NEEDED` or any
error other than `SUCCESS` / `NO_NEIGH`, the native path populates the kernel
tunnel key/options and redirects the packet to `cilium_geneve`.

##### Pros
* Preserves exact kernel behavior for oversized packets and edge cases: enabling
  `bpf.geneve.enabled` never drops a packet that `cilium_geneve` would deliver.

##### Cons
* Requires keeping `cilium_geneve` configured and setting a `tc_index` marker to
  skip re-running `handle_to_overlay()`.

#### Preference: Option 2

Falling back to `cilium_geneve` makes `eth` mode a drop-in optimization that
cannot introduce MTU or routing regressions.

---

### Key Question: How does `eth` mode handle GRO aggregates across kernels, and should `ip` mode be included now?

When hardware or driver GRO on the underlay merges incoming Geneve TCP segments
before TC ingress, the kernel sets `skb->encapsulation` and
`SKB_GSO_UDP_TUNNEL`. Shrinking such an aggregate with `bpf_skb_adjust_room()`
requires `BPF_F_ADJ_ROOM_DECAP_L4_UDP` (upstream `bpf-next` commits `3a39c214fd2c`
and `ec20dee2f2c4`, Linux `7.x+`) to clear those outer UDP tunnel GSO flags so
subsequent segmentation does not break:

* In **`eth` mode**, the agent exports `HAVE_DECAP_L4_UDP=1` when supported
  (decapsulating GRO aggregates natively, which cuts 4-stream TCP retransmits
  5× `2,838 → 563` and boosts `1350B` UDP `10.89 → 12.15 Gbit/s` in our `7.4.0-rc6`
  test) and sets `HAVE_DECAP_L4_UDP=0` on older kernels ($\ge 5.13$) so GRO
  aggregates (`ctx_gso_size(ctx) > 0`) fall back seamlessly to `cilium_geneve`.
* In **`ip` mode**, `cilium_geneve` cannot be used as a fallback for GRO
  aggregates because the kernel `geneve` driver drops non-`ETH_P_TEB` frames, so
  the agent requires `BPF_F_ADJ_ROOM_DECAP_L4_UDP` at startup and refuses to start
  when unsupported. `ip` mode also requires all nodes in the cluster to use `ip`
  mode and a path MTU at least equal to the underlay device MTU (since the kernel
  ignores ICMP PMTU errors for non-`ETH_P_TEB` Geneve packets).

**Open question for reviewers:** Should we include `ip` mode (`bpf.geneve.innerProtocol=ip`)
in the initial PR series (now strictly gated on `BPF_F_ADJ_ROOM_DECAP_L4_UDP` at
agent startup), or land `eth` mode first and add `ip` mode in a follow-up PR?

---

### Impact: Netfilter and Host Stack Entry Interface

* **Netfilter bypass for outer packets:** On the native path, outer UDP Geneve
  packets no longer traverse host netfilter (`LOCAL_OUT`/`POST_ROUTING` on
  egress, `PRE_ROUTING`/`LOCAL_IN` on ingress) or create outer UDP conntrack
  entries. Inner packet netfilter hooks are unchanged, and Cilium's Host
  Firewall continues to evaluate the outer packet before decapsulation.
* **Host stack ingress interface:** Natively decapsulated packets that pass up
  to the local host stack (such as L7 proxy traffic, legacy host routing, or DSR
  without BPF host routing) arrive on the underlay device rather than
  `cilium_geneve`.

## Future Milestones

* **Upstream Linux kernel `collect_md` optimizations to `netdev`:** Submit the
  3 independent `v4` `net-next` series (Series 1 fast-track: `DST_NORCU` +
  single IPv4 `skb_scrub_packet()` + `ip_select_ident_segs()`; Series 2:
  adaptive exponential `__ip_select_ident()` per-CPU batching; Series 3:
  ECMP/XFRM/policy-safe `collect_md` IPv4 route caching) so fallback traffic and
  deployments with `bpf.geneve.enabled=false` benefit on future kernels.
* **Pod headroom pre-reservation (`netkit` / writable `veth` headroom):** Because
  `net/core/rtnetlink.c` rejects `IFLA_HEADROOM` on `veth` via `NLA_REJECT`, use
  `netkit` (`IFLA_NETKIT_HEADROOM`, already wired in Cilium) or upstream
  writable `veth` headroom support to eliminate the `2.1%–2.5%` TX CPU spent in
  `pskb_expand_head()` (`50 B < 52 B`) on both Kernel and Native BPF paths.
* **XDP decapsulation and NodePort acceleration:** Reuse the Geneve header and
  TLV parser in `bpf_xdp.c` (via `bpf_xdp_adjust_head()`) for early XDP
  decapsulation and DSR forwarding.
* **Policy-routing mark in `bpf_fib_lookup()`:** Use `BPF_FIB_LOOKUP_MARK` on
  Linux $\ge 6.10$ to pass `skb->mark` into the outer FIB lookup.
* **VXLAN support:** Apply the same shared `cilium_calls_bpf_overlay` tail-call
  and `cilium_vxlan` fallback architecture to VXLAN.
* **Graduation from beta to default:** Evaluate enabling `bpf.geneve.enabled` by
  default when `tunnelProtocol=geneve` after field validation across kernel
  versions, NIC drivers, and encryption modes.
