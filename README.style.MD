# README and license style for Neotales .NET repositories

Use this guide for repository and package READMEs and MIT license metadata in Neotales .NET libraries. Describe what exists; do not present planned packages, APIs, releases, or support as shipped.

## README shape

Keep the opening useful to a developer:

1. `# <repository-or-package-name>` and one accurate sentence describing it.
2. Installation and a complete example using a real API. Name the NuGet package ID and target frameworks only when project metadata confirms them.
3. Short restore, build, and test commands from the correct working directory.
4. A concise dependency or compatibility note when it affects a user's choice.
5. A License section linking to the license.

Use sentence-case headings, concrete language, and fenced blocks with a language. Avoid unverified badges, release dates, version promises, and performance or security claims without evidence. If an API is not released, identify the sample as source-only and do not imply that it is installable from NuGet.

### Example shape

The following uses `Neotales.Env.Expand`, listed in `std/Core/src/PublicAPI.Unshipped.txt`. It is a current-source example, not a claim of package availability.

````markdown
# Neotales.Core

Core utilities for .NET applications, including environment-variable expansion.

[![Neotales](https://github.com/neotales/brand/raw/main/assets/logo.png)](https://github.com/neotales/dn-std)

## Use

```csharp
using System;
using Neotales;

string expanded = Env.Expand("home: ${HOME}");
Console.WriteLine(expanded);
```

## License

[MIT](https://github.com/neotales/dn-std/blob/dev/LICENSE.md)
````

The sample includes imports, a call, and observable output. For a released package, verify the complete example against its released API and include required setup and cleanup.

### NuGet README links

NuGet renders package README content outside the source repository. Use absolute, stable URLs for links and images that must work on nuget.org. Keep repository-local links useful as well, and verify both destinations when publishing documentation.

### Local development across repositories

Use a package reference when consuming a released package. While developing against a sibling checkout, a project reference can build both projects from local source without waiting for package publication. For example, from `dn/db/src/`:

```sh
dotnet add reference ../../std/Core/src/Neotales.Core.csproj
```

The relative path assumes this workspace layout. Do not commit local staging paths as package dependencies; use the intended package dependency when the consumer is ready to depend on a package.

## MIT license and NuGet metadata

The repository's MIT license is the authority for its wording and attribution. Preserve this copyright line exactly:

```text
Copyright (c) Neotales and x0craft.
```

Keep the complete MIT text and both copyright principals when copying it into a package repository. Do not remove notices from source files or third-party notices when redistributing them. Include the license file and required third-party license texts and notices in the `.nupkg`; the MIT license does not replace a dependency's own terms.

For a NuGet package, choose exactly one licensing representation:

- Set `<PackageLicenseExpression>MIT</PackageLicenseExpression>` to identify the license as MIT; still include the repository's full `LICENSE.md` in the `.nupkg`.
- Or set `<PackageLicenseFile>LICENSE.md</PackageLicenseFile>` and ensure that file is included in the `.nupkg`.

Do not set both `PackageLicenseExpression` and `PackageLicenseFile`. Include third-party notices in the archive as appropriate, for example in `THIRD-PARTY-NOTICES.md`. Before release, inspect the actual `.nupkg` file list and confirm the license and required notice files are present:

```sh
unzip -l path/to/package.nupkg
```

Check that the README license link works on NuGet and that the packed license matches the repository's complete text. These are documentation and packaging practices, not legal advice; consult the relevant rights holder or counsel when applicability is uncertain.

## Before the first release

Before a package has a published NuGet artifact, do not imply registry availability. Give developers the actual project path and local commands. From the workspace root, for example:

```sh
cd std
dotnet restore std.slnx --locked-mode
dotnet build std.slnx -c Release --no-restore
dotnet test --solution std.slnx -c Release --no-build
```

State the SDK version required by that repository and ensure the solution name and commands match its files. Do not invent a package ID, version, workflow badge, or release date.

## Checklist

- [ ] Opening identifies the repository or package and says what it does.
- [ ] Package IDs, frameworks, dependencies, and compatibility claims match project metadata.
- [ ] The C# example includes imports and setup, calls a real API, and shows a result.
- [ ] Commands use the documented SDK, existing solution/project path, and correct working directory.
- [ ] Pre-release instructions do not imply NuGet availability.
- [ ] MIT attribution preserves `Neotales and x0craft` and the complete license text.
- [ ] Exactly one of `PackageLicenseExpression` or `PackageLicenseFile` is configured.
- [ ] The `.nupkg` contains the license and required third-party notices.
- [ ] README links work in the repository and, where needed, on NuGet.
- [ ] No unverified badges, release promises, or unsupported performance/security claims remain.
