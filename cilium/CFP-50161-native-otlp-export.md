# CFP-50161: Native OTLP export for Cilium and Hubble telemetry

**SIG:** Hubble (proposed), with Datapath Monitor and Foundations review  
**Begin Design Discussion:** 2026-11-20  
**Cilium Release:** TBD  
**Authors:** Antonio Jiménez Martínez ([@ajimenez1503](https://github.com/ajimenez1503))  
**Status:** Draft  
**Related Issue:** [cilium/cilium#50161](https://github.com/cilium/cilium/issues/50161)

## Summary

Let operators send Cilium and Hubble telemetry directly to an OpenTelemetry Protocol (OTLP) endpoint. Export runs asynchronously in userspace and is disabled by default. Operators choose which sources to export and can keep their existing Prometheus scrape endpoints, Hubble flow outputs, and local logs. Hubble events are the first delivery milestone. The design also covers Cilium metrics, Hubble metrics, daemon logs, and how other telemetry sources can be added.

## Motivation

Operators who already use OpenTelemetry want Cilium's network observations and component telemetry in the same pipeline as their application telemetry. Today, they can scrape Cilium and Hubble metrics with Prometheus and collect Hubble events from the observer API or flow exporter. Each source needs its own ingestion path and configuration. A native OTLP path would let operators send the selected data to an existing OpenTelemetry Collector or another OTLP-compatible backend. [Cilium and Hubble metrics](https://docs.cilium.io/en/stable/observability/metrics/) · [Hubble flow export](https://docs.cilium.io/en/stable/observability/hubble/configuration/export/)

For example, operators could investigate a network policy drop using the Hubble event and aggregate drop metrics in the same backend. [Issue #50161](https://github.com/cilium/cilium/issues/50161)

## Goals

- Export selected Cilium and Hubble telemetry via OTLP/gRPC or OTLP/HTTP with protobuf, alongside existing outputs.
- Keep exporter work in userspace. Keep gathering, encoding, batching, retries, and network I/O off packet processing and Hubble's observation path. When OTLP is disabled, register no OTLP hooks or metric readers and start no exporter workers, queues, or connections.
- Use one destination configuration across sources and define how future telemetry sources use it. Give operators explicit control over which data leaves the cluster.

## Proposal

### Data to export

| Source | OTLP signal | Delivery | Scope and mapping |
| --- | --- | --- | --- |
| Hubble events | Logs | First track | Start with decoded `Flow` events, including L3/L4 flows, policy verdicts and drops, DNS and HTTP observations, and socket events already represented as flows. Carry the selected flow fields as a structured body. Populate the log timestamp, event name, observing resource, and intrinsic trace context when available. Specify the mapping for `LostEvent`, `AgentEvent`, and `DebugEvent` as part of Hubble event coverage, including which filters and masks apply. |
| Cilium metrics | Metrics | Independent track | Periodically gather existing Cilium agent and operator metric families from their own registries. Define the metric, label, and resource mapping once and reuse it across components where the same registry interface is available. |
| Hubble metrics | Metrics | Independent track | Periodically gather enabled static or dynamic Hubble metrics from Hubble's registry, preserving labels and exemplars where representable. Existing handler selection controls which metrics are produced. |
| Cilium component logs | Logs | Follow-on after design review | Adapt explicitly enabled `slog` output to OTLP LogRecords. Preserve the existing stdout handler and formatting. Start with the agent and assess components individually as their logging and deployment paths are reviewed. |

Envoy and additional signals such as traces and profiles need source-specific designs for collection and OTLP mapping.

### Configuration and lifecycle

Configure a shared OTLP destination with an endpoint, protocol, authentication, TLS settings, and export timeout. Each source independently enables OTLP export with `enabled: true`. The flag defaults to `false` and controls OTLP export for that source. Static and dynamic Hubble export entries keep their own filters and masks. Metric sources configure collection intervals independently. Require a valid shared destination when any source enables OTLP export.

This example enables OTLP export for Cilium metrics and Hubble flows.

```yaml
otlpDestination:
  endpoint: https://otel-collector.observability.svc:4317
  protocol: grpc
sources:
  ciliumMetrics:
    enabled: true
    interval: 30s
  hubbleMetrics:
    enabled: false
  hubbleFlows:
    enabled: true
```

Each process owns its connection to the shared destination. Enabled sources in that process can reuse a gRPC connection or HTTP transport. Logs and metrics keep their own OTLP service calls, batches, and delivery limits. [Maintainer feedback on sharing connections](https://github.com/cilium/cilium/issues/50161#issuecomment-7169966885) · [OTLP exporter configuration](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)

### Metrics conversion

Prototype an in-process Prometheus bridge using the OpenTelemetry Go contrib `MetricProducer` and the existing `Gatherer` interfaces. Drive it with a periodic OpenTelemetry metric reader. Cilium and Hubble retain their own registries and Prometheus endpoints. Hubble currently enables its metric flow processor through the Prometheus server configuration. Initialize metrics when either configured output needs them, with the HTTP listener controlled independently. [Prometheus bridge](https://github.com/open-telemetry/opentelemetry-go-contrib/tree/main/bridges/prometheus) · [Cilium registry](https://github.com/cilium/cilium/blob/v1.20.5/pkg/metrics/registry.go#L85) · [Hubble metrics cell](https://github.com/cilium/cilium/blob/v1.20.5/pkg/hubble/metrics/cell/cell.go#L92)

## Impacts / Key Questions

- **Performance.** Measure allocations and observer throughput with export off, then with a healthy, slow, and unreachable endpoint under event load. With export off, verify that the existing data path performs no OTLP work. With export on, verify bounded memory, drop accounting, and continued Hubble observation and Prometheus scraping during receiver failures.
- **Data and compatibility.** Exercise Prometheus only, OTLP only, both, and neither. Compare metric and exemplar values, verify Hubble static and dynamic export selection, and test that sensitive attributes stay masked. Agree on the first stable event mapping and the policy for metric families whose semantics the bridge cannot preserve.
- **Feedback and recovery.** Use TLS and explicit endpoint authentication as configured. Define how to prevent Hubble's own exporter traffic from feeding back into the same flow export. Test partial success, retryable failures, dynamic updates, and bounded shutdown.
