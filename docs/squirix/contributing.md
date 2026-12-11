# Contributing to Squirix

<!-- description: Report reproducible issues, propose changes, and run the checks needed before submitting a patch. -->

When reporting a problem, include the package version, the smallest configuration that reproduces it, and the
result you expected. Report bugs and API feedback in [GitHub Issues](https://github.com/squirix/squirix/issues).

## How to Help

### Report Bugs

Open a [GitHub issue](https://github.com/squirix/squirix/issues) with a minimal reproduction. For distributed
failures include node and replica counts, deployment mode, version, effective settings with secrets removed, and the
first error.

### Suggest Features

Describe the application task, what the current API does, and where that fails. Include the operation's expected
behavior when a request is retried or interrupted if that affects the proposal.

### Branching Model

Use `develop` for product changes and submit pull requests against it. Changes reach `main` through a release pull
request; release tags are on `main`.

```text
feature/my-fix → develop → main → tag vX.Y.Z
```

### Submit Changes

Branch from the current `develop` and use the SDK in [global.json](https://github.com/squirix/squirix/blob/develop/global.json).
Build the code you changed and run the relevant TUnit projects. Include a deterministic regression case when changing
behavior. Keep commits focused and describe how to verify the change in the pull request.

<!-- markdownlint-disable-next-line MD033 -->
<a id="smoke-and-integration-tests"></a>

### Smoke and Integration

Smoke is a small E2E selection marked `Suite=Smoke`. It launches the built server host in a separate process
and uses the exported SDK and HTTP health/metrics endpoints. It requires a trusted HTTPS development certificate.
After building the solution, run it with:

```text
dotnet test --project tests/squirix.e2e.tests/Squirix.E2ETests.csproj -c Release --no-build --treenode-filter "/*/*/*/*[Suite=Smoke]"
```

Detailed endpoint authentication, startup validation, and trace propagation checks live in server integration tests.
Smoke scenarios and their process fixture cannot reference server or server TestKit namespaces.

### Continuous Integration

Pull requests into develop receive the fast Linux path. Integration and release paths run the relevant
cross-platform matrix. Read the product workflow files for the exact jobs and prerequisites before changing
automation.

## Guidelines

Match the surrounding code and the repository instructions. Keep public contract changes documented. In a
distributed change, explain what happens on retries, partial failure, and recovery before asking for review.

## Documentation

Public site Markdown lives in [squirix/docs](https://github.com/squirix/docs/tree/main/docs/squirix). Verify public examples
against the product checkout that implements them. Keep URLs and anchors usable when moving or rewriting sections.

```bash
bash tools/ci/install-git-hooks.sh
```

Run Markdown lint and check relative links. For a documentation-only change, build or run a specific sample only when
it is needed to validate a changed procedure.

## License

See the product's [Apache 2.0 license](https://github.com/squirix/squirix/blob/main/LICENSE).
