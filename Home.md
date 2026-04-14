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

The public exact release and the maintained public candidate are intentionally
split:

- exact released `main` and Marketplace `1.2.2`: Docker-only and x64-only
- maintained public `develop` candidate: host-default Windows local
  `LabVIEWCLI` plus one bounded expert Docker provider selected through the
  generated settings CLI

Maintained public candidate workflow on `develop`:

1. run `VI History: Prepare Local Runtime Settings CLI`
2. persist the provider, LabVIEW version, and LabVIEW bitness through
   `vihs-runtime-settings --provider <host|docker> --labview-version <major> --labview-bitness <x86|x64>`
3. if VS Code was already open when the CLI updated settings, reload or restart
   the window
4. run `VI History: Check Runtime Readiness`
5. open a trusted Git repository containing an eligible LabVIEW VI
6. run `VI History`
7. select exactly two retained revisions with the commit checkboxes
8. review the explicit compare preflight section, then choose `Compare`
9. review the generated comparison report or the retained blocked/runtime facts

## Installed Runtime Model

- Windows defaults to local `LabVIEWCLI` when the persisted provider is absent
- Docker remains a bounded expert provider selected through the generated
  settings CLI instead of a panel-side picker
- `viHistorySuite.labviewVersion` and `viHistorySuite.labviewBitness` are
  required across both provider classes
- `VI History: Check Runtime Readiness` and `vihs-runtime-settings --validate`
  expose whether the current bundle is `ready`, `needs-image-acquisition`, or
  blocked
- if Docker is selected, the extension derives the governed Windows or Linux
  image family from the current Docker engine and fails closed on unsupported
  `x86`
- exact released `main` stays Docker-only and x64-only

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
- use the explicit compare-preflight workflow

The public Linux smoke surface is:

```bash
npm run public:smoke:linux
```

The public package-preview workflow is:

`public-facade-package-preview.yml`
