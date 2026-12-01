---
layout: wiki
title: "BlastmasterOS 1.0"
permalink: /wiki/blastmasteros-1-0
description: "The BlastmasterOS 1.0 development series, current build information, target platform, and build register."
last_reviewed: "December 1, 2026"
---
**BlastmasterOS 1.0** is the product/version track documented on this page. This article records the current development build and the target operating-system platform. A build number identifies a development snapshot; it does not, by itself, mean that a public release is available.

<blockquote>
<strong>Current development build: Build 67</strong><br>
<strong>Current target: Windows Server 2003</strong>
</blockquote>

## Current build

| Field | Current value |
| --- | --- |
| Product | BlastmasterOS |
| Version track | 1.0 |
| Build number | **Build 67** |
| Build status | Current development build |
| Target operating system | **Windows Server 2003** |
| Release status | Development build; release availability not established by this page |
| Source repository | [BlastmasterOS on GitHub](https://github.com/Blastmaster-Fixup-and-Kleanup-Crew/BlastmasterOS) |

The Windows Server 2003 entry is the **current target**, not a claim that Build 67 has passed all compatibility testing on every physical or virtual configuration. Compatibility should be recorded only after the build has been tested and the results documented.

## About the 1.0 project

BlastmasterOS is an experimental desktop operating-system project based on the ReactOS codebase. Its goal is to provide a familiar desktop environment with compatibility for software and drivers designed for the Windows NT family.

The upstream project and source tree are the authoritative places for implementation details. Features, device support, installation, and application compatibility may be incomplete or unreliable.

### Current desktop direction

The project README describes the built-in Classic, non-composited desktop as the current release experience. DWM compositor, Aero, and Luna source code may be present in the repository for future work, but they are deferred and should not be represented as enabled Build 67 features unless verified otherwise.

See the source repository's [README](https://github.com/Blastmaster-Fixup-and-Kleanup-Crew/BlastmasterOS#readme) and deferred-feature documentation for current implementation boundaries.

## Build register

The 1.0 build register currently tracks only the active development build. Earlier build numbers are omitted until verified historical records are ready to publish.

| Build | Record | Target |
| --- | --- | --- |
| Build 67 | **Current build** — development snapshot | Windows Server 2003 |

### Build record template

When adding details for an earlier or future build, record:

- **Build number and date**
- **Source commit or tag**
- **Target operating system and architecture**
- **Major changes**
- **Known issues**
- **Build and boot-test results**
- **Download or artifact link**, if an official artifact exists

Do not add a download link unless the corresponding artifact is actually published and verified.

## Target platform: Windows Server 2003

Windows Server 2003 is the current target platform recorded for Build 67. The target designation describes the intended compatibility baseline for this development stage. It does not guarantee that every Windows Server 2003 application, driver, API, or hardware configuration is supported.

As compatibility work progresses, document the exact edition/service-pack assumptions, architecture, APIs, drivers, and test environments that have been verified. Keep tested results separate from goals and assumptions.

## Build and test safety

BlastmasterOS is alpha-quality software. Use a virtual machine with disposable storage for development builds. Take snapshots before installation or major changes, and do not use important data disks for experiments.

For every test, record:

1. Build number and source commit.
2. Target platform and architecture.
3. Virtual-machine software or physical hardware details.
4. Boot, installer, desktop, and application test results.
5. Errors, screenshots, and relevant logs.

## Build environment

The related [BosDE (BlastmasterOS Development Environment)]({{ '/wiki/bosde' | relative_url }}) project provides the intended build-toolchain environment. Follow the [BosDE Windows guide]({{ '/wiki/bosde-windows' | relative_url }}) and the current instructions in the source repositories.

## Related documentation

- [BlastmasterOS project overview]({{ '/wiki/blastmasteros' | relative_url }})
- [BosDE overview]({{ '/wiki/bosde' | relative_url }})
- [BosDE on Windows]({{ '/wiki/bosde-windows' | relative_url }})
- [Troubleshooting]({{ '/wiki/troubleshooting' | relative_url }})

## Project source and upstream acknowledgement

- [BlastmasterOS source repository](https://github.com/Blastmaster-Fixup-and-Kleanup-Crew/BlastmasterOS)
- [ReactOS project](https://github.com/reactos/reactos)

BlastmasterOS is an independent project based on ReactOS. Consult the repository's license and attribution files before redistributing source or binaries.
