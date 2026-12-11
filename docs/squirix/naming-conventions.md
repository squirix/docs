# Naming Conventions

<!-- description: Use the right spelling for the product, NuGet packages, source directories, and C# namespaces. -->

Use the spelling that matches the thing a reader must locate or type. The package name and the C# namespace can
appear in the same sentence with different capitalization.

## Lowercase `squirix`

Use lowercase for the product, repository, NuGet IDs, and dotted project-directory names. Examples include
`squirix.server.tool`, `src/squirix.server`, and `tests/squirix/squirix.unit-tests`.

The tool package and the executable have different names:

```bash
dotnet tool install --global squirix.server.tool
squirix-server run
```

## PascalCase `Squirix`

Use declared names for namespaces, classes, assemblies, and project filenames, such as `Squirix.Client`,
`SquirixClient`, and `Squirix.Server.csproj`. Keep the declared casing of settings names, environment keys,
and metrics. For example, `Squirix` is a settings section and `SQUIRIX_*` is an environment prefix.

## Ambiguous Cases

In mixed prose, introduce the NuGet ID when the reader installs something and the namespace when they import it.
Keep filenames, command names, and identifiers in code style so readers can copy their exact spelling.
