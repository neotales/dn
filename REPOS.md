# Repository inventory

Package counts and dependencies describe family scope; they do not assert that every package has shipped. These are internal package prerequisites, not a requirement to publish an upstream package first. Use local project references to develop dependent sources together; see [README.style.MD](README.style.MD).

| Repository | Packages | Internal package prerequisites | Status |
| --- | ---: | --- | --- |
| `dn-std` | 8 | None required | Existing repository |
| `dn-db` | 2 | None | Planned |
| `dn-clearscript` | 1 | None | Planned |
| `dn-retry` | 4 | `std/Core` (existing alpha candidate; no release promise) | Planned |
| `dn-crypto` | 5 | None for the included packages | Repository established |
| `dn-gotmpl` | 3 | `std` and `crypto` | Planned |
| `dn-ssh` | 1 | `std` and `crypto` | Planned |
| `dn-docker` | 8 | `std`, `gotmpl`, and `ssh`; HCL and OCI packages are included in this family | Planned |

`std`, `db`, `clearscript`, and the five included `dn-crypto` packages require no package from another Neotales repository. The other dependencies describe package prerequisites for consumers; local project references can be used during development without waiting for package publication.

The five `dn-crypto` packages are Crypto, X509, Age, KeePass, and Configuration.KeePass. OTP packages are excluded for now; those deferred packages require `std/Secrets`.
