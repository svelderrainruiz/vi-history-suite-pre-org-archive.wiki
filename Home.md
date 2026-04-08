# vi-history-suite

`vi-history-suite` is a Visual Studio Code extension for reviewing LabVIEW VI
history in Git repositories.

## If You Installed The Extension

Start here if you want to use the installed extension on a local Git
repository. You do not need to fork the repo or learn the branch model for
this path.

Use these pages first:

- [Install And Release](Install-And-Release)
- [User Workflow](User-Workflow)
- [Comparison Reports And Dashboard Review](Comparison-Reports-And-Dashboard-Review)

Local workflow summary:

1. install or start Docker Desktop or Docker, then confirm `docker info`
   succeeds in the same session that will run VS Code
2. open a trusted Git repository containing an eligible LabVIEW VI
3. run `VI History`
4. select one commit checkbox
5. select a second distinct commit checkbox
6. if Docker is ready and the governed image is missing, wait for first-use
   image acquisition
7. review the generated comparison report

## Installed Runtime Model

- the installed extension compare path is Docker-only and x64-only
- Docker CLI plus a running Docker daemon are prerequisites for the first
  compare
- the compare workflow is repo-agnostic for trusted Git repositories with a
  tracked VI and at least two modifying commits
- the extension-user compare flow is checkbox-selected: the second distinct
  commit checkbox triggers the comparison report automatically
- no host LabVIEW installation is required for the installed extension path

## Runtime Model

- on Windows, the extension uses the governed container image that matches the
  current Docker daemon engine
- on Linux hosts, the extension uses the governed Linux container image
- when the selected image is missing, first use pulls it with visible progress
- if Docker is not installed yet, not running yet, or the selected image
  cannot be acquired, the extension fails closed instead of probing host
  LabVIEW

## Source Evaluation And Codespaces

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [Review Public LabVIEW VI Changes](Review-Public-LabVIEW-VI-Changes)
- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)

Use the source-evaluation lane when you want to inspect the repo, run the
extension in a devcontainer/Codespace, or test a public GitHub/GitLab repo
through the maintained fork-owner procedures.

When you are evaluating the next public candidate, use `develop` rather than
GitHub's default `main` branch.

## More Reading

- [User Workflow](User-Workflow)
- [Install And Release](Install-And-Release)
- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [Review Public LabVIEW VI Changes](Review-Public-LabVIEW-VI-Changes)
- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)
- [Comparison Reports And Dashboard Review](Comparison-Reports-And-Dashboard-Review)
- [Current State](Current-State)

## Public Development Path

The public repo is expected to work in a Docker-capable devcontainer or
Codespace:

- open the repo on `develop` in a devcontainer/Codespace
- let `npm ci` complete
- optionally run `npm run public:repo:clone -- --repo-url <https-url>` for a
  public `https://github.com/...` or `https://gitlab.com/...` target repo
- press `F5` to launch the extension host
- trigger the checkbox-selected compare flow on a tracked VI

The public Linux smoke surface is:

```bash
npm run public:smoke:linux
```

The public package-preview workflow is:

`public-facade-package-preview.yml`
