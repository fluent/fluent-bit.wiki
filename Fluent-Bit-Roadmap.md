Fluent Bit offers an efficient Telemetry Agent to manage your infrastructure data, including logs, metrics, and traces.

Our community of developers operates on a rapid development cycle, addressing general bug fixes and continuously redefining and optimizing the platform for future workloads where performance, energy efficiency, and seamless integrations are crucial.

This document provides a high-level overview of the project's roadmap, outlining key milestones and the timelines our community is working toward.

Just so you know, this document focuses on major new releases, which happen every three months. It does not include the more frequent weekly or bi-weekly updates that primarily address general fixes.

## Roadmap

The active development branch in GIT master is version __4.0__.

### Important dates

> The release schedule is not fixed and it's accommodated based on new upcoming features coming from different individuals and companies contributing to the project.

- [ ] June 30, 2025: Fluent Bit v4.1
  - Jaeger Remote Sampling (pull / publish)
- [x] April 01, 2025 ([Observability Day @ KubeCon Europe 2025](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/co-located-events/observability-day/))
  - Fluent Bit v4 __Official Release__
- [x] March 23, 2025
  - Fluent Bit v4 __CODE FREEZE__
    - only minor bug fixes 
    - no new functionality or new things can be added after this date
- [x] Jan 30, 2025 
  - Until Jan 30, branch `3.1` receives only security updates. No more changes after that date.
- [x] Dec 30, 2024
  - __4.0__ development begins. GIT master versioning are bumped to `4.0`.
- [x] Nov 10, 2024
  - Fluent Bit v3.2 release
- [x] Aug 30, 2024 
  - [x] Master branch which reflects __3.1__ will be moved to it own branch with name `3.1`
  - [x] __3.2__ development begins. GIT master versioning are bumped to `3.2`.


## What's coming ?

On every release cycle there are many enhancements and fixes in general. The following list is a very high level view of what we will be ship. Note that this is not written in stone and might be adjusted based on project priorities.


### Fluent Bit v4.0 ([milestone 62](https://github.com/fluent/fluent-bit/milestone/62))

- Processors: conditional logic
- [Zig](https://ziglang.org/) language support
- Tracing: tail sampling
- character encoding: Using tut8e or other non-ASCII encoding support libraries to support CJK code point, GBK and ShiftJIS (plus Southeastern asia languages, such as thai: ISO-8859-11 if possible) translation. 
- windows: Read system certificates by user specified conditions: logical store name or thumbprint of certificates 
- Fluent Bit Logs input plugin: capture internal Fluent Bit logs (rather than ingest+parse) in similar way to Fluent Bit Metrics for downstream usage in filters/processors/outputs.
- WIP...

### Previous Releases

#### Fluent Bit v3.2 ([milestone 61](https://github.com/fluent/fluent-bit/milestone/61))

- Lower energy consumption: heavy profiling to reduce unnecessary calls.  
- Higher performance: keep investing in higher-throughput at a lower cost. 
- Simplified YAML configuration.
- Add support for new Signal types:
  - Blob
  - Profiling
- Metrics metadata handling
- Platforms and Architectures: 
  - IBM s390x support
  - [QNX](https://blackberry.qnx.com/en)

## Versioning

Fluent Bit uses the concept of major and minor versions. As of November 2024, we are on the v3.2 release series. In this case, 3.2 is considered a major, and every major is released every 3 or 4 months.


