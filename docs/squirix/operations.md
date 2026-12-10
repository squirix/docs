# Operations

Use this page to check packages, deployment limits, and upgrade prerequisites. If a node is already failing, see
the [operational runbook](operational-runbook.md).

## Build and test

Use the SDK selected by the product's [global.json](https://github.com/squirix/squirix/blob/develop/global.json).
Run these commands from the product checkout. Build against the default target before checking release packaging.

```bash
dotnet restore squirix.slnx
dotnet build squirix.slnx --configuration Release
dotnet dev-certs https --trust
dotnet test --solution squirix.slnx --configuration Release --no-build
```

```bash
dotnet build squirix.slnx --configuration Release -p:SquirixTargetFramework=net11.0
dotnet test --solution squirix.slnx --configuration Release --framework net11.0 --no-build -p:SquirixTargetFramework=net11.0
```

## Release packages

The release build packages the SDK, host library, tool, and caching adapter. Release packages carry .NET 10 and .NET 11
assets. Match the package versions across the deployment.

```bash
dotnet run --file tools/internal/sqr-release-validate.cs --
```

Use the published tool for a standalone node. Build a source host and client together when verifying unreleased changes.

## Current limitations

Plan within the deployed mode's limits:

- The public cache API provides single-key operations. It does not offer transactions across owners.
- Topology is static. Automatic failover needs an eligible replicated configuration, not just more bootstrap addresses.
- Versions can differ in wire contracts or storage formats. Check the release before starting a new binary on an existing directory.
- Local journal quotas do not bound all bytes under the data directory. Size storage for snapshots and any replica logs.

Use [Clustering](clustering.md), [Persistence](persistence.md), and [Performance](performance.md) for deployment decisions.

<!-- markdownlint-disable-next-line MD033 -->
<a id="roadmap-directional"></a>

## Check release behavior

Read the [release notes](release-notes/v0.2.0.md) for released packages. When reporting code from an unreleased
checkout, record the commit along with the server, client, and adapter versions.

## Upgrades and recovery

Use the [upgrade runbook](operational-runbook.md#upgrade) to check compatibility and validate recovery before
reopening traffic. Keep a stopped backup associated with the exact settings, package version, and serializer used to
write it.

## Contributing and feedback

Send a minimal reproduction and deployment details through [GitHub
Issues](https://github.com/squirix/squirix/issues). See [Contributing](contributing.md) for where to make a change.

## Naming conventions

Use the [naming reference](naming-conventions.md) when writing commands, package names, and C# examples.
