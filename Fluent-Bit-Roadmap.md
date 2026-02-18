# Fluent Bit Roadmap

Fluent Bit offers an efficient Telemetry Agent to manage your infrastructure data, including logs, metrics, and traces.

Our community of developers operates on a rapid development cycle, addressing general bug fixes and continuously redefining and optimizing the platform for future workloads—where performance, energy efficiency, and seamless integrations are crucial.

This document provides a high-level overview of the project's roadmap, outlining key milestones and the timelines our community is working toward.

> 💡 For version-specific maintenance information, including which branches are actively maintained and by whom, see our [MAINTENANCE.md](https://github.com/fluent/fluent-bit/blob/master/MAINTENANCE.md).

---

## Roadmap

The active development branch in `git master` is version __5.0__.

### Release Timing Note (Updated on Feb, 2026)

Due to the extended development and testing period of Fluent Bit v4.1, the time window between the v4.1 and v4.2 releases is shorter than usual.

This adjustment ensures that upcoming features originally targeted for v4.1—but deferred for stability reasons—can now land sooner under the v4.2 cycle.
As a result, v4.2 development started immediately after the 4.1 release, and its release cadence is intentionally tighter than the typical quarterly cycle.

### Important Dates

> The release schedule is flexible and adjusts based on contributions and upcoming feature priorities.

- [ ] **Mar 23, 2026**
  - Fluent Bit v5.0 __Official Release__
- [x] **Nov 09, 2025**
  - Fluent Bit v4.2 __Official Release__
- [x] **Oct 17, 2025**
  - branch `master` (formerly v4.1) branched off as `4.1`
  - branch `master` now represents 4.2 (dev)
- [x] **Sep 25, 2025** 
  - Fluent Bit v4.1 __Official Release__: https://fluentbit.io/announcements/v4.1.0/
- [x] **April 01, 2025** – [Observability Day @ KubeCon Europe 2025](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/co-located-events/observability-day/)
  - Fluent Bit v4 __Official Release__
- [x] **March 23, 2025** – Fluent Bit v4 __CODE FREEZE__
  - Only minor bug fixes permitted after this date
- [x] **Jan 30, 2025**
  - Final day for `3.1` branch to receive security updates
- [x] **Dec 30, 2024**
  - __v4.0__ development begins; `master` version bumped to 4.0
- [x] **Nov 10, 2024** – Fluent Bit v3.2 release
- [x] **Aug 30, 2024**
  - `master` (formerly v3.1) branched off as `3.1`
  - `master` now begins v3.2 development

---

## What’s Coming?

Each release cycle includes dozens of enhancements and fixes. Below is a high-level view of key initiatives in progress or recently completed.

### Fluent Bit v5.0 ([milestone 93](https://github.com/fluent/fluent-bit/milestone/93)) 

- Overall performance improvements (data encoding, processors)
- New Zig SDK for components like input, processors and outputs
- Stronger OpenTelemetry readiness, including improvements across logs, metrics, traces, and profiles handling.
- Improved reliability and operational behavior around backpressure, buffering, and secure auth flows.

### Fluent Bit v4.2 ([milestone 83](https://github.com/fluent/fluent-bit/milestone/90)) 

- Flexible routing (metadata aware)
- Routing Metrics
- Performance improvements
- Memory Allocator: look for a replacement for Jemalloc since it's not receiving updates, but while is stable it don't support ARM64 (64kb page sizes)

---

### Previous Releases

#### Fluent Bit v4.1 ([milestone 83](https://github.com/fluent/fluent-bit/milestone/83)) 

- JSON parsing performance improvements (SIMD)
- Tail parsing performance improvements (SIMD)
- Extended internal pipeline metrics
- Refactoring of interfaces
  - OpenTelemetry
  - Kubernetes
- Metrics conversion
- Jaeger Remote Sampling (pull / publish) (External Golang plugin)
- others

#### Fluent Bit v4.0 ([milestone 62](https://github.com/fluent/fluent-bit/milestone/62))

- Processors: conditional logic
- [Zig](https://ziglang.org/) language support
- Tracing: tail sampling
- Character encoding: support for CJK, GBK, Shift-JIS, and Thai (ISO-8859-11)
- Windows: support for reading system certificates based on user-specified conditions
- Internal logs input plugin: capture Fluent Bit logs for processing like metrics

#### Fluent Bit v3.2 ([milestone 61](https://github.com/fluent/fluent-bit/milestone/61))

- Energy optimizations via deep profiling
- Performance improvements
- Simplified YAML configuration
- Support for new signal types:
  - Blob
  - Profiling
- Enhanced metrics metadata handling
- Platform support:
  - IBM s390x
  - [QNX](https://blackberry.qnx.com/en)

---

## Versioning

Fluent Bit follows a structured versioning model with **major versions** (e.g., 4.0, 4.1, 4.2) released every 3–4 months. Patch releases are issued more frequently to address bugs, regressions, or critical updates.

To learn which versions are currently maintained and the support lifecycle of each, visit our [MAINTENANCE.md](https://github.com/fluent/fluent-bit/blob/master/MAINTENANCE.md).