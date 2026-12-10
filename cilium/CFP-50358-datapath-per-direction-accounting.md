# CFP-50358: Per-direction conntrack accounting in side BPF maps

**SIG: SIG-Datapath** ([View all current SIGs](https://docs.cilium.io/en/stable/community/community/#all-sigs))

**Begin Design Discussion:** 2026-11-30

**Cilium Release:** 1.21

**Authors:** Simone Magnani <simone.magnani@isovalent.com>

**Status:** Draft

## Summary

Cilium's connection tracking (CT) maps know that a connection exists, but not
how much traffic it carried in each direction. This CFP proposes to move the
packet and byte accounting out of `struct ct_entry` and into a set of opt-in
side LRU maps, keyed by the very same tuple as the CT maps, holding RX and TX
packet and byte counters for each tracked connection.

The feature is enabled with `--bpf-conntrack-dir-accounting` (Helm
`bpf.ctDirAccounting`). It deprecates the existing `--bpf-conntrack-accounting`
(Helm `bpf.ctAccounting`) in v1.21, which I propose to remove in v1.22, giving
back 16 bytes in the CT entry.

This CFP only covers the datapath and the agent plumbing (map lifecycle, GC,
sizing, `cilium-dbg`). How these counters are consumed (metrics, a Hubble API,
CLI) will be discussed in a separate CFP, and it builds on what is proposed here.

## Motivation

### Why accounting in the datapath

Answering "how many bytes did this connection move, and in which direction?"
is not really possible with Cilium today:

* Hubble flows are events: they can be dropped by the ring buffer or the rate
  limiter, and they carry no byte counts. A total can only be rebuilt by summing
  events and hoping nothing was lost.
* Hubble and Prometheus flow metrics are aggregated by label. They tell that
  traffic exists between two workloads, not which connections produced it.
* `cilium-dbg bpf ct list` shows tuples and lifetimes, but no volume.

The CT lookup is the one place in the datapath every tracked packet goes
through, with the tuple and the direction already at hand, so it is the natural
(and cheapest) place to count. The main use case I have in mind is staying below
the per-flow and per-VM network limits enforced by cloud providers, where
whether the budget is spent by many small flows or by a few heavy ones changes
what to do about it. The same data also answers other recurring questions: top
talkers, noisy neighbours on a node, capacity planning per namespace or per
exposed service.

### Why not in the CT entry

Up until v1.15 the CT entry held per-direction packet and byte counters
(`rx_packets`, `rx_bytes`, `tx_packets`, `tx_bytes`), but they were removed to
make room for other fields (e.g. DSR). What survived is
`bpf-conntrack-accounting`, which keeps a single packet counter and a single
byte counter in `struct ct_entry`, with no split by direction. Bringing the
per-direction counters back into the CT entry is not an option, for several
reasons.

**There is no space left.** `struct ct_entry` is full, and any new field has to
fight for the few reserved bits left. Four more `u64` would not fit without
growing it.

**Growing the CT entry disrupts connections.** Changing the value size of the CT
maps makes the agent recreate them at the next restart, which means losing all
the tracked connections on upgrade *and* on downgrade. This is a cost every
user would pay, including those who will never enable accounting. Shrinking the
counters to `u32` would avoid the resize, but it then needs userspace to follow
wrap-arounds across agent restarts, and anyone reading the raw maps (e.g.
`cilium-dbg`, bpftool) would still see overflowed values.

**Not everybody wants accounting.** Counting has a cost on every packet (one
more lookup and a few atomic adds) and a memory cost proportional to the number
of tracked connections. Most users don't need per-connection volumes, and they
shouldn't pay for them. With counters in the CT entry, the memory is always
allocated, even when the feature is disabled. With a side map, disabling the
feature means the maps are not created at all, and the datapath code is pruned
at load time.

**A separate map can evolve on its own.** Once the counters live in their own
map, their layout is decoupled from the CT entry. We can change the counting
scheme (e.g. per-CPU values, see [Counting scheme](#counting-scheme)), add
fields or change the size of the map without touching the CT maps (e.g. drop
counters), so without ever disrupting connections. At the same time, the CT
entry can evolve without having to care about accounting.

**It frees space in the CT entry.** Once `bpf-conntrack-accounting` is gone,
its two `u64` in `struct ct_entry` become reserved and available for other
data (e.g. a policy cookie), without changing the size of the value.

## Goals

* Cumulative packets and bytes per direction (RX/TX) for each tracked
  connection.
* No change to the size of `struct ct_entry` nor to the layout of the CT maps,
  to avoid recreating them and disrupting live connections on upgrade or
  downgrade.
* Opt-in, with no datapath nor memory cost when disabled.
* A memory footprint that is bounded and accounted for in the dynamic map
  sizing.
* Each packet is accounted at most once per connection, regardless of how many
  CT lookups it goes through.
* A deprecation path for `bpf-conntrack-accounting`, freeing its space in the CT
  entry.

## Non-Goals

* Consumers of the counters (Prometheus metrics, Hubble API, `hubble` CLI).
  These are the subject of a separate CFP I'll open in the next release.
* Per-packet or per-flow visibility, history or rates. Counters are cumulative,
  and it is up to the consumer to derive rates.
* Exact accounting under map pressure (see
  [Consistency with the CT map](#consistency-with-the-ct-map)). This is not a
  billing system.
* L7 accounting, TCP state, RTT or retransmissions.

## Proposal

### Overview

```
                    +---------------------+        +--------------------------+
  ct_lookup{4,6} -->| cilium_ct{4,6}_*    |  <-->  | cilium_*_ct_stats_*{4,6} |
  ct_create{4,6} -->| (unchanged)         |  same  | rx/tx packets and bytes  |
                    +---------------------+  key   +--------------------------+
                               ^                                 ^
                               |        CT GC (agent)            |
                               +-------- deletes both -----------+
```

For each CT map, a stats map with the same key and type of eviction is created
when the feature is enabled. The datapath updates the stats entry wherever it
looks up or creates the CT entry, and the agent's CT GC removes the stats entry
together with its CT entry.

### Datapath maps

The stats maps mirror the CT maps one to one: one per address family and per
protocol class (TCP vs. non-TCP), and the same for the per-cluster CT maps used
by Cluster Mesh with overlapping Pod CIDRs (`ENABLE_CLUSTER_AWARE_ADDRESSING`).

| CT map | Stats map |
|---|---|
| `cilium_ct4_global` | `cilium_global_ct_stats_tcp4` |
| `cilium_ct_any4_global` | `cilium_global_ct_stats_any4` |
| `cilium_ct6_global` | `cilium_global_ct_stats_tcp6` |
| `cilium_ct_any6_global` | `cilium_global_ct_stats_any6` |
| `cilium_per_cluster_ct_{tcp,any}{4,6}` | `cilium_per_cluster_ct_stats_{tcp,any}{4,6}` |

They are `BPF_MAP_TYPE_LRU_HASH` maps keyed by `struct ipv{4,6}_ct_tuple`, with
the following value:

```c
struct ct_stats {
	__u64		rx_packets;
	__u64		rx_bytes;
	__u64		tx_packets;
	__u64		tx_bytes;
};
```

Their size mirrors the CT map they are paired with, so that every tracked
connection can have its stats entry. There is no separate knob for it: the CT
size options (and the dynamic map sizing) apply to both.

The per-cluster stats maps are maps-of-maps, like their CT counterparts. Back
when the per-cluster CT maps were added, putting the cluster ID in the CT key
was considered and discarded, as it would have changed the CT maps. I kept the
same structure here, so that each inner map keeps its own LRU eviction and GC,
and the stats map for a tuple is always found the same way as its CT map.

### Datapath accounting

All the CT helpers (`ct_lookup{4,6}`, `ct_lazy_lookup{4,6}`, `ct_create{4,6}`)
take the stats map paired with the CT map they operate on, and callers pick it
with `get_ct_stats_map{4,6}()` / `get_cluster_ct_stats_map{4,6}()`, mirroring
`get_ct_map{4,6}()`. Passing `NULL` disables accounting for that call site.

* On `ct_create`, once the CT entry is inserted, a stats entry is created with
  the first packet accounted in the direction of the lookup.
* On a `ct_lookup` hit, the stats entry is updated with atomic adds:
  `CT_INGRESS` goes to RX, `CT_EGRESS` and `CT_SERVICE` go to TX. If the stats
  entry is missing (evicted by the LRU, or the connection predates the feature),
  the packet is not accounted.
* The packet length is `ctx_full_len()`, the same as `bpf-conntrack-accounting`.
  Packets dropped after the CT lookup (e.g. by policy) are therefore accounted,
  and whether the L2 header is included depends on the hook. Both are to be
  spelled out in the documentation.

Everything is guarded by the `enable_conntrack_dir_accounting` load-time
config, so the code is pruned by the verifier when the feature is off.

### Double accounting

Some packets go through more than one CT lookup on the same node. Accounting
for the following cases happens twice:

* **`TUPLE_F_SERVICE` entries.** A connection through a service has a service
  entry (client to VIP, pre-DNAT) and a regular entry for the post-DNAT flow,
  which carries the `rev_nat_index` to map it back to the service. Accounting
  both double the TX counters of service traffic, and cost one more lookup per
  packet and one more stats entry per connection. We can think of accounting
  Service entries only under DSR, where the LB node does not create a post-DNAT
  entry for remote backends, and the service entry is the only one tracking the
  connection there.
* **SNAT and Host Firewall.** With the host firewall and BPF masquerading,
  connections of host IPs that need SNAT are tracked on the same CT entry by
  both the host policy lookups in `bpf_host` and the SNAT CT lookups. Here, we
  can skip the accounting in the SNAT path when the host firewall is enabled
  and the address belongs to the host, as the HostFw already accounts for it.
  This also covers RevSNAT in XDP, as the packet then goes through `bpf_host`.
* **`TUPLE_F_IN` / `TUPLE_F_OUT` entries.** Pod-to-pod traffic on the same node
  is tracked once per endpoint, producing two entries with mirrored tuples and
  swapped RX/TX. These are two distinct CT entries, so the datapath accounts
  both, and it is up to the consumer to keep one of them.

### Counting scheme

I evaluated four schemes, as BPF programs run with `BPF_PROG_TEST_RUN` (numbers
in the [appendix](#appendix-benchmarks)):

1. `percpu`: per-CPU LRU hash keyed by tuple. No contention, but memory grows
   with the number of CPUs, which might prevent adoption on large nodes.
2. `cpukey`: LRU hash keyed by tuple and CPU ID. No contention and no per-CPU
   duplication by default, but the GC has to understand the CPU part of the key,
   and the number of entries grows with the number of CPUs serving a flow.
3. `atomic`: LRU hash keyed by tuple, updated with atomic adds. Smallest
   footprint, but the cache line bounces when several cores update the same flow
   (regardless of the direction).
4. `atomicdir`: like `atomic`, keyed by tuple and direction. Bounces only within
   a direction, but takes twice the entries.

`percpu` wins on the hit path, but only by a little: 25-39 ns against 46-70 ns
for `atomic`, with a baseline of 10-19 ns without any counter update. The
exception is a single flow hit by several cores, where `atomic` takes 133 ns
against 27 ns on 4 CPUs. Once the map is full and entries get evicted, though,
`percpu` is the slowest, as every insert allocates and zeroes a value per CPU.

I opted for `atomic`: it is the smallest, needs no change in the GC, and its
worst case (one very hot flow touched by many cores) is not the usual one on a
node. Since this integrates with the whole datapath, I'd rather start simple
and not over-optimize on day 0 (there might be other bottlenecks in our
datapath, which would nullify a percpu benefit). As the counters live in their
own map, switching to another scheme later (or letting users choose) doesn't
affect the default connection tracking (i.e. no disruptions, worst case an
entry would display reset counters).

### Agent

* `--bpf-conntrack-dir-accounting` (Helm `bpf.ctDirAccounting`, default `false`)
  creates and pins the stats maps, and sets `enable_conntrack_dir_accounting`
  for the datapath.
* Each `ctmap.Map` is paired with its stats map: they are opened and closed
  together, and the CT GC deletes the stats entry along with the CT entry
  (including the per-cluster maps). `cilium-dbg bpf ct flush` thus prunes the
  stats too.
* The stats maps are accounted for in the dynamic map sizing, so that enabling
  the feature doesn't exceed the memory budget computed for the BPF maps.
* Outside the agent (e.g. `cilium-dbg`), the stats map is opened on a best-effort
  basis: when it is not pinned (feature disabled), the CT map is used on its own.

### `cilium-dbg`

* `cilium-dbg bpf ct stats [cluster <id>]` dumps the global stats maps, or the
  per-cluster ones of the given cluster.
* `cilium-dbg bpf ct list` appends the per-direction counters to each CT entry
  that has a stats entry, and includes them as `Stats` in the JSON/YAML output.
  The two lookups are not atomic, so the counters may slightly lag behind the CT
  entry.

Example of output:

```bash
❯ kubectl --namespace=kube-system exec -i -t cilium-pk8n9 -- cilium bpf ct stats
TCP IN 10.244.1.181:55066 -> 10.244.1.185:4240  RxPackets:2 RxBytes:235 TxPackets:1 TxBytes:141
TCP OUT 172.18.0.2:38118 -> 172.18.0.3:6443  RxPackets:0 RxBytes:0 TxPackets:1 TxBytes:66
TCP OUT 172.18.0.2:38102 -> 172.18.0.3:6443  RxPackets:3 RxBytes:416 TxPackets:4 TxBytes:299
TCP OUT 10.244.1.181:53174 -> 10.244.0.24:4240  RxPackets:0 RxBytes:0 TxPackets:1 TxBytes:66
TCP OUT fd00:10:244:1::951f:48734 -> fd00:10:244::345f:4240  RxPackets:2 RxBytes:172 TxPackets:2 TxBytes:172
TCP OUT fc00:c111::2:44046 -> fc00:c111::3:4240  RxPackets:1 RxBytes:86 TxPackets:2 TxBytes:172

❯ kubectl --namespace=kube-system exec -i -t cilium-pk8n9 -- cilium bpf ct list
TCP OUT 172.18.0.2:38102 -> 172.18.0.3:6443 expires=26390 RxFlagsSeen=0x18 LastRxReport=18390 TxFlagsSeen=0x1a LastTxReport=18387 Flags=0x0010 [ SeenNonSyn ] RevNAT=0 SourceSecurityID=0 BackendID=0 NatPort=0 RxPackets=7 RxBytes=1291 TxPackets=7 TxBytes=1054
TCP OUT 172.18.0.2:38118 -> 172.18.0.3:6443 expires=18442 RxFlagsSeen=0x00 LastRxReport=0 TxFlagsSeen=0x02 LastTxReport=18382 Flags=0x0000 [ ] RevNAT=0 SourceSecurityID=0 BackendID=0 NatPort=0 RxPackets=0 RxBytes=0 TxPackets=1 TxBytes=66
TCP IN 10.244.1.181:55066 -> 10.244.1.185:4240 expires=26384 RxFlagsSeen=0x12 LastRxReport=18384 TxFlagsSeen=0x18 LastTxReport=18384 Flags=0x0010 [ SeenNonSyn ] RevNAT=0 SourceSecurityID=1 BackendID=0 NatPort=0 RxPackets=2 RxBytes=235 TxPackets=1 TxBytes=141
TCP OUT 10.244.1.181:53174 -> 10.244.0.24:4240 expires=18448 RxFlagsSeen=0x00 LastRxReport=0 TxFlagsSeen=0x02 LastTxReport=18388 Flags=0x0000 [ ] RevNAT=0 SourceSecurityID=0 BackendID=0 NatPort=0 RxPackets=0 RxBytes=0 TxPackets=1 TxBytes=66

ICMP IN 10.244.1.181:0 -> 10.244.1.185:0 related expires=18444 RxFlagsSeen=0x02 LastRxReport=18384 TxFlagsSeen=0x00 LastTxReport=0 Flags=0x0000 [ ] RevNAT=0 SourceSecurityID=1 BackendID=0 NatPort=0

TCP OUT fc00:c111::2:44046 -> fc00:c111::3:4240 expires=26384 RxFlagsSeen=0x11 LastRxReport=18384 TxFlagsSeen=0x12 LastTxReport=18384 Flags=0x0011 [ RxClosing SeenNonSyn ] RevNAT=0 SourceSecurityID=0 BackendID=0 NatPort=0 RxPackets=1 RxBytes=86 TxPackets=2 TxBytes=172
TCP OUT fd00:10:244:1::951f:48734 -> fd00:10:244::345f:4240 expires=26389 RxFlagsSeen=0x10 LastRxReport=18388 TxFlagsSeen=0x12 LastTxReport=18389 Flags=0x0010 [ SeenNonSyn ] RevNAT=0 SourceSecurityID=0 BackendID=0 NatPort=0 RxPackets=2 RxBytes=172 TxPackets=2 TxBytes=172
```

### Deprecation of `bpf-conntrack-accounting`

`--bpf-conntrack-accounting` (Helm `bpf.ctAccounting`) is deprecated in v1.21 in
favour of `--bpf-conntrack-dir-accounting`. Both can be enabled at the same time
during the transition. In v1.22 the option is removed, and `packets` and
`bytes` in `struct ct_entry` become `reserved4` and `reserved5`, keeping the
size of the value unchanged.

## Impacts / Key Questions

### Impact: memory

Each stats entry is the tuple plus 32 bytes: 14 + 32 for IPv4 and 38 + 32 for
IPv6, hash map overhead excluded. With the default CT sizes (524288 TCP plus
262144 non-TCP entries per family) that is about 36 MB for IPv4 and 55 MB for
IPv6, before the LRU bookkeeping. This is the main reason for the opt-in, and
it is accounted for in the dynamic map sizing.

### Impact: datapath cost

A packet on a tracked connection pays one more hash lookup and two atomic adds,
plus one more insert on connection creation. The microbenchmarks give 25-135 ns
depending on contention, against a 10-19 ns baseline, but with tiny working
sets: a stats map of tens of MB adds cache pressure they don't capture. I still
have to produce end-to-end numbers (throughput, CPU and latency with realistic
flow counts and churn), as well as the verifier complexity on the oldest
supported kernels.

### Impact: consistency with the CT map

The stats map and the CT map are separate LRUs and evict independently. A stats
entry can be evicted while its connection is alive, and the connection is then
no longer accounted until it is re-created; or it can outlive its CT entry until
the next GC pass. When a client reuses the tuple of a closing connection, the
stats entry restarts together with the new CT entry, so a consumer diffing two
reads may see counters going backwards.

As long as the stats maps fit the working set (which is the case by default, as
they mirror the CT maps), the counters are accurate. Under pressure, they become
lower bounds.

### Impact: upgrade, downgrade and toggling

Disabled by default, and no existing map changes. Enabling it adds the pinned
stats maps, and connections already tracked are not accounted until they are
re-created. Disabling it again leaves the CT maps untouched. Upgrading to v1.22
with `bpf-conntrack-accounting` enabled stops the old accounting, but doesn't
recreate the CT maps. Any current value due to `bpf-conntrack-accounting` would
not be ported into the new map, where counters will re-start from scratch.

### Key Question: create the stats entry on a lookup miss?

Today a missing stats entry on lookup is ignored, so connections that predate
the feature, or whose stats entry got evicted, are not accounted anymore.

#### Option 1: ignore the miss (current)

* Pros: no extra insert on the hot path, and a connection never shows partial
  counters as if they were complete.
* Cons: long-lived connections are never accounted after enabling the feature,
  or after an eviction.

#### Option 2: create it with `BPF_NOEXIST`

* Pros: long-lived connections are accounted from the first packet after the
  miss.
* Cons: one more insert (and possibly an eviction) on the hot path under
  pressure, and the counters don't cover the whole lifetime of the connection.

### Key Question: removal of `bpf-conntrack-accounting` in v1.22

Is one release of deprecation enough? The old option has no consumer in Cilium
other than `cilium-dbg bpf ct list`, and per-direction counters are a superset
of it, but external tools reading the raw CT maps might rely on it.

### Key Question: accounting scope (future)

Should operators be able to restrict accounting to a subset of connections
(e.g. only connections sourced from the host, or leaving the node) to bound the
memory and per-packet cost, or is accounting every tracked connection enough
for a first release? The source identity is already at hand in the CT create
and lookup call sites, while the destination one would need to be passed down.

## Future Milestones

### Consumers

Prometheus metrics, a Hubble API to retrieve the counters per node and
cluster-wide, and the related CLI. These will be proposed in a separate CFP.

### Alternative counting schemes

With end-to-end numbers at hand, revisit the counting scheme, possibly with a
flag to choose between `percpu` (more memory, less CPU) and `atomic`. This only
changes the stats maps.

### Reuse of the freed CT entry space

The 16 bytes freed in `struct ct_entry` by the removal of
`bpf-conntrack-accounting` can host other data, e.g. a policy cookie.

### Cluster-aware IPv6

The per-cluster stats maps are wired in `bpf_lxc` for IPv4 only, like the
per-cluster CT maps they mirror. IPv6 follows whenever the per-cluster CT maps
are used for IPv6.

## Appendix: benchmarks

Average ns per packet, lower is better, CPU governor `performance`, 3M
repetitions. A run with no counter update takes 10-19 ns.

All the numbers come from a single laptop (Intel Core Ultra 7 165H, hybrid P/E
cores, 24 MiB L3, Linux 6.17), so they are meant to compare the schemes with
each other, not to predict the overhead on a production node.

Hit path, common LRU, no eviction:

| Scenario | percpu | cpukey | atomic | atomicdir |
|---|---|---|---|---|
| 2 CPUs, 1 flow | 25 | 26 | 70 | 33 |
| 2 CPUs, 16 flows | 26 | 27 | 49 | 33 |
| 4 CPUs, 1 flow | 27 | 27 | 133 | 74 |
| 4 CPUs, 16 flows | 26 | 27 | 59 | 58 |
| RSS, 4 CPUs, 1024 flows | 37 | 43 | 62 | 55 |
| RSS, 6 CPUs, 1024 flows | 39 | 38 | 65 | 58 |
| same flow, 6 CPUs, 1024 flows | 33 | 32 | 46 | 57 |

Eviction, 65k flows over a 1024-entry map:

| Scenario | percpu | cpukey | atomic | atomicdir |
|---|---|---|---|---|
| common LRU, RSS 4 CPUs | 850 | 584 | 599 | 611 |
| common LRU, RSS 6 CPUs | 1411 | 1281 | 1312 | 1022 |
| common LRU, same flow 6 CPUs | 1416 | 1279 | 1314 | 1024 |
| `NO_COMMON_LRU`, RSS 4 CPUs | 285 | 131 | 130 | 131 |
| `NO_COMMON_LRU`, RSS 6 CPUs | 303 | 147 | 147 | 149 |
| `NO_COMMON_LRU`, same flow 6 CPUs | 298 | 144 | 144 | 144 |
