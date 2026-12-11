# Overview

<!-- description: Find the SDK and server packages, try a shared cache, and choose whether to enable persistence or replication. -->

Squirix is a distributed cache for .NET applications. Start a server, connect clients, and use a named cache to
share values between processes. Enable persistence or replication when the deployment needs the corresponding
recovery or availability guarantee.

[![CI](https://github.com/squirix/squirix/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/squirix/squirix/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![NuGet](https://img.shields.io/nuget/vpre/squirix?color=004880&label=NuGet&logo=nuget&logoColor=white)](https://www.nuget.org/profiles/squirix)
[![.NET 10 and 11](https://img.shields.io/badge/.NET-10%20and%2011-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet)
[![Slack](https://img.shields.io/badge/Slack-join-4A154B?logo=slack&logoColor=white)](https://squirix.slack.com)

Distributed cache for **.NET 10 and .NET 11**. Apps use the `Squirix` client SDK over TCP with optional TLS; server nodes own
cache state, routing, durability, and ops endpoints.
Replica groups favor consistency over availability (CP in CAP, PC/EC in PACELC); see [consistency](consistency.md#cap-and-pacelc).

[Why Squirix?](architecture/why-squirix.md) shows how the cache behaves during a network split, leader crash, and retry.

[Website](https://squirix.io/) · [Getting started](https://squirix.io/docs/getting-started/) · [Blog](https://squirix.io/blog/)

[Release notes](https://github.com/squirix/squirix/releases)

[![Powered by NDepend](assets/powered-by-ndepend.png)](https://www.ndepend.com/)

## NuGet Packages

Choose a package by process role. Most applications need only the SDK or the distributed caching adapter. Install the
tool or server library on the host that owns cache state.

| Package | Role |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| [`squirix`](https://www.nuget.org/packages/squirix/) | Client SDK — `SquirixClient`, `ICache<T>`, serialization |
| [`squirix.server`](https://www.nuget.org/packages/squirix.server/) | Server runtime — routing, durability, and cache hosting |
| [`squirix.server.tool`](https://www.nuget.org/packages/squirix.server.tool/) | Standalone `squirix-server` global tool |
| [`squirix.extensions.caching`](https://www.nuget.org/packages/squirix.extensions.caching/) | `IDistributedCache` provider for HybridCache L2 |

## Quick Start

Start one loopback server and connect a client using matching package versions. The default profile stores entries in
memory and is intended for local evaluation. Follow [Getting started](getting-started.md) for setup, exact commands, TLS
and JWT examples, and an expected result. To keep entries through a restart, enable [persistence](persistence.md#enable-persistence)
before writing them.

## How It Works

The client chooses the cache name and encodes the value. The receiving server routes each key to the owner or
current group leader. Acknowledgement depends on the deployment's mode. See [Architecture](architecture.md) for the
request path and [Consistency](consistency.md) for failure outcomes.

## Microsoft Distributed Caching

Use the [IDistributedCache adapter](distributed-cache.md) to share HybridCache L2 across application processes. Each process still controls its own L1 expiration.

## Examples

- [Share a typed value between processes](examples/shared-cache/README.md).
- [Verify a HybridCache L2 hit](examples/hybrid-cache/README.md).
- [Run a containerized client](examples/docker-client/README.md) or [observe a leader failure](examples/docker-client/FAILOVER.md).

## Documentation

Start with [setup](getting-started.md), then look up the [client API](api.md) or [server settings](configuration.md).
Choose [clustering](clustering.md) and [persistence](persistence.md) according to the failures the deployment must tolerate.
Keep the [operational runbook](operational-runbook.md) available for incidents.

## Contributing

Use [Contributing](contributing.md) to reproduce a problem or propose a change. For a report, include the version, deployment mode, and result you observed.

## SAST Tools

[PVS-Studio](https://pvs-studio.com/pvs-studio/?utm_source=website&utm_medium=github&utm_campaign=open_source) -
static code analyzer for Enterprise (C, C++, C#, Go, and Java) and Web (JS and TS) development.

## License

Apache-2.0 — see [LICENSE](https://github.com/squirix/squirix/blob/main/LICENSE).
