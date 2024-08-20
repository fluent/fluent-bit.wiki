Fluent Bit, provides you an efficient Telemetry Agent to manage your infrastructure data such as Logs, Metrics and Traces. 

Our community of developers, works in a rapid-development cycle, working on general bug fixes but as well redefining and optimizing the experience for future workloads where performance, low cost energy and integration matters.

The following document describe the roadmap of the project from a very high-level perspective

## Roadmap

The active development branch in GIT master is version __3.1__, this is the latest stable series.

### Important dates

- Aug 30, 2024 
  - Master branch which reflects __3.1__ will be moved to it own branch with name `3.1`
  - __3.2__ development begins. GIT master versioning are bumped to 3.2.
- Oct 30, 2024
  - Fluent Bit v3.2 release
- Jan 30, 2024 
  - Until Jan 30, branch `3.1` receives only security updates. No more changes after that date.
- March 20, 2025
  - Fluent Bit v4 release

## What's coming ?

On every release cycle there are many enhancements and fixes in general. The following list is a very high level view of what we will be ship. Note that this is not written in stone and might be adjusted based on project priorities.

### Fluent Bit v3.2 ([milestone 61](https://github.com/fluent/fluent-bit/milestone/61))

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

### Fluent Bit v4.0 ([milestone 62](https://github.com/fluent/fluent-bit/milestone/62))

- [Zig](https://ziglang.org/) language support
- Tracing: head and tail sampling
 
## Versioning

Fluent Bit uses the concept of major and minor versions. As of July 2021, we are on the v1.8 release series. In this case, 1.8 is considered a major, and every major is released every 3 or 4 months.

The release schedule is not fixed and is accommodated based on new upcoming features coming from different individuals and companies contributing to the project.
