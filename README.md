# dn

Workspace root and shared contributor guidance for Neotales .NET libraries; each library directory is an independent repository.

## Start here

Install the .NET SDK supported by the library you intend to work on. Place the independent `neotales/dn-std` checkout here as `std/`, then run from inside it. The workspace root is not a .NET solution and has no parent build:

```sh
cd std
dotnet --info
dotnet restore
dotnet build
dotnet test
```

Public clone availability for `dn-std` was not verified; obtain its clone URL from the repository owner or existing checkout configuration. `std/` is ignored here on purpose; it must remain an independent Git checkout. Use the library's README for its actual SDK requirements, project paths, and test commands.

## What belongs here

This repository holds shared workspace documentation and contributor templates. It does not contain product or automation code. Library repositories are separate clones, not submodules, and are not included in a root solution or build.

`std` is the requested checkout location for `neotales/dn-std`; public availability was not verified. Other directory names are only organizational proposals until a repository exists:

| Family | Example checkout | Status |
| --- | --- | --- |
| Standard library | `std/` | Intended checkout; public availability not verified |
| ClearScript integration | `clearscript/` | Proposed |
| Database | `db/` | Proposed |
| Cryptography | `crypto/` | Proposed |
| Retry and resilience | `retry/` | Proposed |
| SSH | `ssh/` | Proposed |
| Go-template compatibility | `gotmpl/` | Proposed |
| Docker integration | `docker/` | Proposed |

Do not create a directory from this list unless its independent repository exists and you are intentionally cloning it.

## Package and dependency guidance

Each package should identify its stable package ID, repository, source, license, target frameworks, and dependencies in its project metadata and README. Use NuGet package metadata (including `PackageId`, `Description`, `PackageProjectUrl`, `RepositoryUrl`, `RepositoryType`, and `PackageLicenseExpression` or `PackageLicenseFile`) consistently with the package's actual contents.

Before adding a third-party dependency, check its supported frameworks, maintenance status, transitive dependencies, and license terms. Record the dependency and license in the package documentation or inventory; include required license notices when redistributing binaries. Do not infer that a dependency is acceptable merely because NuGet can restore it.

## Contributing

Read [AGENTS.md](AGENTS.md) for workspace rules and [README.style.MD](README.style.MD) before writing a library README. Public API documentation belongs with the public symbol: state units, defaults and absence semantics, ownership, side effects, failure behavior, and concurrency constraints that a signature cannot express.

## License

This workspace is licensed under the [MIT License](LICENSE.md).
