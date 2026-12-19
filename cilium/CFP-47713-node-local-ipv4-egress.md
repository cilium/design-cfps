# CFP-47713: Node-local IPv4 assignment for egress for IPv6-only pod networks.

**SIG:** SIG-Network, SIG-IPAM, SIG-Datapath

**Begin Design Discussion:** 2026-12-04

**Cilium Release:** TBD

**Authors:** Cameron Stewart (cstewart@atlassian.com)

**Status:** Draft

**Related Issue:** [cilium/cilium#47713](https://github.com/cilium/cilium/issues/47713)

## Summary

Assigning IPv4 addresses out of a host local pool for outbound IPv4
communication.

## Motivation

Currently with an IPv6 only cluster provisioned with cilium, to talk to external
IPv4 addresses DNS64 and an external NAT64 gateway is required. This adds cost
as well as additional latency.

Secondly using DNS64 does have some limited compatibility issues with some
applications.

In scenarios where nodes are still allocated IPv4 addresses there is no need for
an external translation layer.

## Goals

- Pods can reach external IPv4 without a separate node.
- Cilium policies are enforced for both IPv4 and IPv6 traffic.
- Pod IPv4 addresses do not need to be routable.

## Non-Goals

- Inbound IPv4 and pod to pod IPv4 traffic is not supported.
- Support for this within clusters where nodes do not have IPv4 addresses (that
  said support for 464xlat in those clusters could be considered)
- Inbound traffic support with Nodeports (though could be also considered)

## Proposal

### Configuration

Compared to an IPv6 only cluster, IPv4 is kept enabled and IPv4 masquerading is
enabled. A `ipv4-egress-local-cidr` is

```yaml
data:
  enable-ipv4: "false"
  enable-ipv6: "true"
  ipv4-egress-local-cidr: "192.168.254.0/24"
```

### Allocation

When `ipv4-egress-local-cidr` is provided a each cilium agent would
automatically assign an address cidr each pod interface.

Outbound IPv4 traffic would go via this new allocated IP

### Intereaction with Kubernetes API

These addresses need to be ignored when interacting with Kubernetes objects
notably the `CiliumEndpoint` objects and `CiliumNode`, `Node`. The cni command
also does not return these IPs. In other words outside the node just appears as
a regular IPv6 node.

### Cilium Policy

The cilium can be applied to existing traffic. As cross node traffic on IPv4 is
not supported there is no need for the `ipCache` to be used for matching
destinations. Within a single node all IPv4 traffic between pods will be blocked
to provide consistency with behaviour when pods are on separate node as well as
to simplify the implementation

### Address choice

This design provides the option to pick the CIDR it would be expected this is
usually RFC1918 space. Using link local while it would work can conflict with
other addresses as well change DNS resolution order. Notability with DNS64 it
would result in preferencing the NAT64 gateway instead of native IPv4

### Cilium internal addresses for IPv4

Router IP: kept to enable configuration for IPv4 routes.

Health IP: not allocated since node ips are not reachable.

Ingress IP: not allocated since pod traffic would be only via IPv6

### Interaction with other Cilium features

With this Cilium not set up routes either through `autoDirectNodeRoutes=true` or
`routingMode=tunnel`.

Not supported with `cni.chainingMode` since the other CNI would managed IPAM.

## Alternatives

### DNS64/NAT64

Alternatively, cilium could implement NAT64/DNS64 on each node. This is not an
unreasonable option however it does seem less superior to natted IPv4.

### Cluster wide IPv4 range

Another possible implementation uses a cluster wide IPv4 network. This seems to
have a limited effect on simplying the implementation and requires operators to 
reserve an unnecessarily large range. 

## Future

### IPv4 nodeports for IPv6 only pods.

While not directly related this would separately require enabling the IPv4 data
path in IPv6 only clusters.

### 464xlat CLAT

For IPv6 only clusters it would be possible to build upon this to support 464xlat
where pods still have a local IPv4 address which then translates to IPv6 to be
sent to an external NAT64 gateway. As DNS64 would cater to most cases the benefit
of this may be limited.
