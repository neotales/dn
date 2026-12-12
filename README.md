# dn

Workspace root for Neotales .NET libraries: shared contributor guidance and an inventory of independent library repositories.

## Start with `std`

From this workspace root, clone `neotales/dn-std` as an independent repository:

```sh
git clone git@github.com:neotales/dn-std.git std
```

Then run the SDK and solution commands from inside `std/`:

```sh
cd std
dotnet --version
dotnet restore std.slnx --locked-mode
dotnet build std.slnx -c Release --no-restore
dotnet test --solution std.slnx -c Release --no-build
```

The required SDK is `11.0.100`. Each family follows one version across its packages. Keep builds scoped to the child repository; this workspace has no parent solution or build. [REPOS.md](REPOS.md) is the inventory and package-dependency map.

## Library families

| Family | Checkout | State and scope |
| --- | --- | --- |
| Cryptography | `crypto/` | Established as `neotales/dn-crypto`: Crypto, X509, Age, KeePass, and Configuration.KeePass. OTP packages are deferred and would require `std/Secrets`. |

## Workspace boundaries

This repository contains shared documentation and templates, not library implementation or automation code. Each library directory is a separate Git clone, not a submodule. Do not add a parent MSBuild solution or project references between child repositories.

Read [AGENTS.md](AGENTS.md) before contributing and follow [README.style.MD](README.style.MD) when writing READMEs or package license metadata.

## License

This workspace uses the [MIT License](LICENSE.md).
