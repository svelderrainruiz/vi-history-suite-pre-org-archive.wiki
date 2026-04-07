# vi-history-suite

`vi-history-suite` is a Visual Studio Code extension for reviewing LabVIEW VI
history in Git repositories.

## Public Product Shape

- the installed extension compare path is Docker-only and x64-only
- the compare workflow is repo-agnostic for trusted Git repositories with a
  tracked VI and at least two modifying commits
- the extension-user compare flow is checkbox-selected: the second distinct
  commit checkbox triggers the comparison report automatically
- no host LabVIEW installation is required for the installed extension path
- the public GitHub repo is now the actual source-facing product surface, not
  just a release kit

## Runtime Model

- on Windows, the extension uses the governed container image that matches the
  current Docker daemon engine
- on Linux hosts, the extension uses the governed Linux container image
- when the selected image is missing, first use pulls it with visible progress
- if Docker is unavailable or the selected image cannot be acquired, the
  extension fails closed instead of probing host LabVIEW

## Start Here

- [User Workflow](User-Workflow)
- [Install And Release](Install-And-Release)
- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [Clone Public Repo In Codespace](Clone-Public-Repo-In-Codespace)
- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)
- [Manual Actor Framework Clone](Manual-Actor-Framework-Clone)
- [Comparison Reports And Dashboard Review](Comparison-Reports-And-Dashboard-Review)
- [Current State](Current-State)

## Public Development Path

The public repo is expected to work in a Docker-capable devcontainer or
Codespace:

- open the repo in a devcontainer/Codespace
- let `npm ci` complete
- optionally run `npm run public:repo:clone -- --repo-url <https-url>` for a
  public GitHub or GitLab target repo
- press `F5` to launch the extension host
- trigger the checkbox-selected compare flow on a tracked VI

The public Linux smoke surface is:

```bash
npm run public:smoke:linux
```

The public package-preview workflow is:

`public-facade-package-preview.yml`
