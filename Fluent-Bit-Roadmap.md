# Fluent Bit Roadmap

Fluent Bit offers an efficient Telemetry Agent to manage your infrastructure data, including logs, metrics, and traces.

Our community of developers operates on a rapid development cycle, addressing general bug fixes and continuously redefining and optimizing the platform for future workloads—where performance, energy efficiency, and seamless integrations are crucial.

This document provides a high-level overview of the project's roadmap, outlining key milestones and the timelines our community is working toward.

> 💡 For version-specific maintenance information, including which branches are actively maintained and by whom, see our [MAINTENANCE.md](https://github.com/fluent/fluent-bit/blob/master/MAINTENANCE.md).

---

## Roadmap

The active development branch in `git master` is currently version __5.0__.

Fluent Bit v5.0 is considered stable and continues to receive active maintenance through the `5.0.x` release series, including bug fixes, performance improvements, and selected minor feature enhancements.

A dedicated `5.0` branch is expected to be created soon as the project gradually transitions development focus toward __5.1__.

### Release Timing Note (Updated on May, 2026)

Following the Fluent Bit v5.0 release, the project continues active development through the `5.0.x` series while preparing the transition toward v5.1.

As part of this process, a dedicated `5.0` maintenance branch is expected to be created soon, allowing `master` to progressively become the development branch for v5.1 while preserving stability and fast patch delivery for existing v5.0 users.

### Important Dates

> The release schedule is flexible and adjusts based on contributions and upcoming feature priorities.

- [ ] **Jul 31, 2026**
  - Fluent Bit v5.1 __Official Release__
- [ ] **TBD (Q2 2026)**
  - branch `master` (formerly v5.0) branched off as `5.0`
  - branch `master` begins v5.1 development
- [x] **Mar 23, 2026**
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

### Fluent Bit v5.1 ([milestone TBD](https://github.com/fluent/fluent-bit/milestones))

- Expanded processor ecosystem and pipeline optimizations
- Continued OpenTelemetry interoperability improvements
- Reliability and performance enhancements across the telemetry pipeline
- Additional operational visibility and diagnostics improvements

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

Fluent Bit follows a structured versioning model with **major versions** (e.g., 4.0, 4.1, 4.2, 5.0, 5.1) released every 3–4 months. Patch releases are issued more frequently to address bugs, regressions, or critical updates.

To learn which versions are currently maintained and the support lifecycle of each, visit our [MAINTENANCE.md](https://github.com/fluent/fluent-bit/blob/master/MAINTENANCE.md).