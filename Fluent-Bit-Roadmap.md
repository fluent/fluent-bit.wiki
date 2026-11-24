Fluent Bit is a lightweight telemetry agent for collecting, processing, and routing logs, metrics, and traces. The project focuses on performance, resource efficiency, and interoperability across Kubernetes, cloud, and on-premises environments.

This page tracks upcoming milestones, the current stable release, and highlights from previous releases.

> For supported branches, maintainers, maintenance windows, and backport policies, see [MAINTENANCE.md](https://github.com/fluent/fluent-bit/blob/master/MAINTENANCE.md) and the [security policy](https://github.com/fluent/fluent-bit/security/policy).

---

## Roadmap

Fluent Bit **v6.0** is the next major release. We’re targeting [KubeCon + CloudNativeCon Europe 2027](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/) in Barcelona, Spain. Fluent Bit **v5.2** is the current stable release series.

### Important Dates

> Upcoming release dates are targets and may change as the release scope takes shape.

- [ ] **March 15–18, 2027** — Target release window for Fluent Bit v6.0 at KubeCon + CloudNativeCon Europe in Barcelona.
- [x] **November 2026** — Fluent Bit v5.2 introduced at [KubeCon North America](https://fluentbit.io/events/kubecon-na-2026/) in Salt Lake City.
- [x] **August 5, 2026** — [Fluent Bit v5.1.0 released](https://fluentbit.io/announcements/v5.1.0/).
- [x] **March 24, 2026** — [Fluent Bit v5.0.0 released](https://fluentbit.io/announcements/v5.0.0/).

---

## What’s Coming?

### Fluent Bit v6.0

- **OpenTelemetry Arrow protocol support.** Add support for exchanging telemetry over OpenTelemetry Arrow, enabling Fluent Bit to interoperate with pipelines that use Apache Arrow for columnar transport.
- **Lightweight data transformation with CFL views.** Build a transformation mechanism on top of CFL data structure views so processors can access and update the fields they need with fewer copies and less repeated decoding and encoding. Measure CPU usage, memory usage, and throughput with both memory and filesystem buffering.
- **Fluent Bit Studio for configuration testing and deployment.** Extend [Fluent Bit Studio](https://studio.fluentbit.io/) so users can build configurations, run them against sample telemetry using Fluent Bit’s WebAssembly runtime, inspect pipeline output, and export tested configurations for deployment.

We’ll share details on protocol coverage, benchmarks, release candidates, and upgrade guidance as the release scope takes shape. Follow [GitHub milestones](https://github.com/fluent/fluent-bit/milestones) for development progress.

---

## Current Stable Release

### Fluent Bit v5.2

Fluent Bit 5.2 added typed scripting, accelerated OpenTelemetry log pipelines, and improved buffering and delivery under backpressure.

- **Fluent Typed Scripting (FTS).** Added a native processor that runs Lua policies on logs, metrics, and traces while preserving typed values and OpenTelemetry context.
- **Faster OpenTelemetry log processing.** Optimized OTLP JSON and Protobuf paths and combined compatible Content Modifier operations into a single pass. In the published memory-buffered OTLP/HTTP JSON benchmark, adding one log attribute with native Content Modifier reached 1.50 million records per second, 7.2× the throughput of 5.1 for that workload.
- **More efficient filesystem buffering.** Reduced disk allocation for low-volume streams and processed large log buffers in bounded windows.
- **Destination-aware throttling.** HTTP, OpenTelemetry, Elasticsearch, and OpenSearch outputs can pause delivery to busy destinations and honor supported retry hints. Waiting through a cooldown does not consume retry attempts.
- **System logs in OpenTelemetry format.** Added `journald_otel` to map systemd journal records to OpenTelemetry logs with severity, host, and process information.
- **Experimental browser SDK and Fluent Bit Studio beta.** The WebAssembly SDK runs Fluent Bit in the browser. The [Fluent Bit Studio beta](https://studio.fluentbit.io/) lets users build and try pipelines in the browser.

[Release notes](https://fluentbit.io/announcements/) · [KubeCon North America release overview and benchmarks](https://fluentbit.io/events/kubecon-na-2026/)

---

## Previous Releases

### Fluent Bit v5.1

Fluent Bit 5.1 expanded multi-worker ingestion, added integrations, and improved reliability across the telemetry pipeline.

- **Multi-worker network ingestion.** Added opt-in listener concurrency for TCP, UDP, Forward, TCP Syslog, and HTTP-based inputs, with bounded queues and metrics for ingress pressure.
- **Faster batched ingestion.** Reduced allocation and record-counting overhead for OTLP/HTTP Protobuf logs and batched packed Forward frames before handing them off to the engine.
- **New integrations.** Added Google Cloud Storage output and Event Tracing for Windows input. Extended GPU metrics with NVIDIA NVML support, including MIG and per-process metrics.
- **Expanded output formats.** Added Apache Arrow and Parquet output for Amazon S3. Across the series, Kafka gained Avro and optional Protobuf serialization with Confluent Schema Registry integration.
- **Transport and security.** Added FIPS mode, certificate reloading, HTTPS proxy support, and DTLS for Syslog. Later 5.1 updates added TLS certificate revocation checks and stronger ingestion resource limits.
- **5.1.x reliability and integrations.** Maintenance releases improved storage-limit enforcement, partial bulk retries for Elasticsearch and OpenSearch, replay of persisted trace chunks, Tail log rotation, and shutdown under load. They also added built-in JSON multiline parsing, Google Cloud Storage Workload Identity Federation, and Google SecOps Chronicle API support.

[5.1.0 release notes](https://fluentbit.io/announcements/v5.1.0/) · [5.1.x release history](https://fluentbit.io/announcements/) · [5.1 upgrade notes](https://docs.fluentbit.io/manual/5.1/installation/upgrade_notes)

### Fluent Bit v5.0 ([milestone 93](https://github.com/fluent/fluent-bit/milestone/93))

- Improved HTTP ingestion concurrency and pipeline performance.
- Expanded OpenTelemetry support across logs, metrics, traces, and profiles.
- Added processing and compression capabilities and expanded OAuth2 support.
- Improved backpressure handling, buffering, and pipeline diagnostics.

[5.0.0 release notes](https://fluentbit.io/announcements/v5.0.0/)

### Fluent Bit v4.2 ([milestone 90](https://github.com/fluent/fluent-bit/milestone/90))

- Metadata-aware routing and routing metrics.
- Pipeline performance improvements.
- The roadmap also tracked an investigation into allocator alternatives for ARM64 systems with 64 KiB pages.

### Fluent Bit v4.1 ([milestone 83](https://github.com/fluent/fluent-bit/milestone/83))

- SIMD performance improvements for JSON and Tail parsing.
- Expanded internal pipeline metrics and added metrics conversion.
- Refactored OpenTelemetry and Kubernetes interfaces.
- Jaeger Remote Sampling with pull and publish support through an external Go plugin.

### Fluent Bit v4.0 ([milestone 62](https://github.com/fluent/fluent-bit/milestone/62))

- Conditional logic for processors and tail sampling for traces.
- [Zig](https://ziglang.org/) language support.
- Additional character encoding support, including CJK encodings, GBK, Shift-JIS, and ISO-8859-11 for Thai.
- Windows system certificate selection based on user-defined conditions.
- An input plugin for processing Fluent Bit’s own logs through the pipeline.

### Fluent Bit v3.2 ([milestone 61](https://github.com/fluent/fluent-bit/milestone/61))

- Performance and energy-efficiency improvements informed by profiling.
- Simplified YAML configuration and improved metrics metadata handling.
- Blob and profiling support.
- Support for IBM s390x and [QNX](https://blackberry.qnx.com/en).

See the [release notes archive](https://fluentbit.io/announcements/) for the complete release history.

---

## Versioning

Major releases advance the first version number, such as 5.0 to 6.0. Minor releases deliver features within a major series, such as 5.1 to 5.2. Patch releases provide bug fixes, regression fixes, security updates, and selected low-risk improvements.

See [MAINTENANCE.md](https://github.com/fluent/fluent-bit/blob/master/MAINTENANCE.md) for the support lifecycle of each release series.