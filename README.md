# sbom-upload

A reusable GitHub Actions workflow that generates a CycloneDX BOM for a repository with [cdxgen](https://github.com/CycloneDX/cdxgen) and uploads it to my [Dependency-Track](https://dependencytrack.org/) instance. It needs no secrets or variables in the calling repository.

cdxgen reads the repository's lockfiles and installs nothing. It records which packages the project depends on directly, workspace packages included, so Dependency-Track can draw the dependency graph.

## Use it

Add `.github/workflows/sbom.yml` to a repository:

```yaml
name: SBOM

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

jobs:
  sbom:
    permissions:
      contents: read
      id-token: write
    uses: XargsUK/sbom-upload/.github/workflows/sbom.yml@main
```

Each run replaces the project's components in Dependency-Track, which then keeps checking them against new vulnerabilities by itself, so a run per push to the default branch is enough.

| Input | Default | |
|---|---|---|
| `project-version` | The branch or tag name | Project version in Dependency-Track |
| `path` | `.` | Directory to scan |

The project is named after the repository and created on the first upload. An upload from the default branch is marked as the project's latest version.

## How it is authorised

The job asks GitHub for an OIDC token, which GitHub signs and which names the repository and the workflow the job is running. The upload endpoint checks that signature, and accepts the upload only if the repository belongs to XargsUK and the job is running this workflow from its `main` branch, so call it at `@main`, not a tag or commit. That is why the calling job needs `id-token: write`, and why there is nothing to configure per repository.

Since this workflow is the only code the endpoint lets upload, and it takes the project name from the calling repository, a repository can only upload to its own project.

The work is split into two jobs. The first checks the repository out and generates the BOM, with no access to the token. The second holds the token and runs nothing from the repository: it only receives the BOM and uploads it.

The endpoint accepts BOM uploads and nothing else. It is not usable from other accounts: to use this elsewhere, fork it and point `UPLOAD_URL` and `AUDIENCE` at your own.
