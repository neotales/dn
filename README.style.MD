# README style for Neotales .NET repositories

Use this guide for root and package READMEs in Neotales .NET library repositories. Explain what a developer can install and run today; do not advertise proposed packages as shipped.

## Required shape

1. `# <repository-or-package-name>` and one sentence describing the released capability.
2. A short status statement when the package is not yet published; omit unverified version numbers, badges, and release promises.
3. Prerequisites and a runnable install/use example. Name the package ID and target framework only when verified in the project metadata.
4. Commands to restore, build, and test from the correct directory. Link to package-specific instructions where a repository contains multiple projects.
5. A license section linking the actual license file.

## Samples

Prefer complete C# samples that include required namespaces, setup, the call, and a visible result. Keep examples aligned with a released API. If no released API exists yet, label the sample as illustrative or omit it rather than inventing a signature.

Use fenced code blocks with a language. Commands must be executable from the stated working directory. Do not use ellipses in code that is presented as pasteable.

## Package and dependency facts

Document the package ID, supported target frameworks, and required dependencies from the project files. Identify third-party dependencies and their licenses, and note any redistribution obligations that affect users. Distinguish runtime dependencies from development/test-only dependencies.

Do not claim compatibility, performance, security properties, or support windows without evidence. Avoid badges for packages, releases, workflows, or documentation that do not exist.

## Style

Use concise, concrete prose and sentence-case headings. Explain boundaries where a caller might otherwise misuse the API; detailed caller contracts belong in XML documentation at the public symbol as well as useful guides. Keep project-specific guidance in the project repository rather than duplicating the same topic in this workspace.
