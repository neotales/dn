# dn workspace

This repository is a documentation and coordination workspace for Neotales .NET libraries. It is not a .NET solution, package, or monorepo build root.

## Independent repositories

Clone each library into its named child directory, for example:

```sh
git clone https://github.com/neotales/dn-std.git std
```

Every child is an independent Git repository. Do not add submodules, a parent solution, or project references across child repositories. Build and test from inside the repository being changed, following its own README. Only shared root documentation and explicitly maintained templates or inventory belong in this repository; do not commit code here.

The `std` checkout is `neotales/dn-std`. `clearscript`, `db`, `crypto`, `retry`, `ssh`, `gotmpl`, and `docker` are proposed family names, not claims that corresponding packages or repositories have shipped. Confirm a repository exists before cloning or documenting its API.

## Branches and commits

Use `dev` as the integration branch; do not create `main` or `master`. Keep changes scoped and commit with a conventional prefix such as `docs:`, `chore:`, or `feat:` followed by what the commit accomplishes. Do not push, tag, or publish a package unless the repository owner explicitly asks.

## Library design and API review

Every public API proposal or change must pass all four review gates:

1. **API clarity:** Names and types communicate meaning. Specify units, ranges, defaults, and what missing, null, empty, or zero mean.
2. **Low-level hooks:** Provide extension points where callers need control over underlying .NET behavior, without forcing callers to depend on implementation internals.
3. **Performance and memory:** Consider allocation, copying, buffering, lifetime, and disposal costs. Measure performance claims; do not label code fast without evidence.
4. **Defensive design:** Define invalid-input handling, expected exceptions, partial effects, cancellation, concurrency, and resource ownership. Avoid silently masking failure.

Put caller-critical contracts on XML documentation at the public symbol, not only in a guide. Explain the facts the signature cannot carry: ownership, side effects, failure guarantees, cancellation, and concurrency. A complete example should use the released API and show relevant cleanup or failure handling.

## Documentation and agents

Use [README.style.MD](README.style.MD) for package and repository READMEs. Keep public project documentation in the relevant library repository; cross-project general knowledge belongs in the shared knowledge corpus, not duplicated here.

AI agents must follow these repository instructions and the target library's own `AGENTS.md`. Consult the available specialist skills for documentation, .NET coding, testing, and review when the active harness provides them. A listed role or skill is guidance, not a claim that it is installed or available in every environment. Never put credentials, tokens, private keys, or real secret values in a repository.
