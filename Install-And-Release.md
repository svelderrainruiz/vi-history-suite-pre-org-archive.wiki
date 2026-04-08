# Install And Release

## Version Line

- retained exact-version releases: `v0.2.0`, `v1.0.0`, `v1.0.1`, `v1.0.2`, `v1.0.3`, `v1.0.4`, `v1.0.5`, `v1.0.6`, `v1.1.0`, `v1.2.0`, `v1.2.1`, `v1.2.2`
- burned exact-version line: `v1.0.2`
- current exact-version line: `v1.2.2`
- current published package line on `main`: `1.2.2`
- current develop package line on `develop`: `1.2.2`
- active exact release candidate line on `develop`: `v1.2.2`
- no `release/1.2.2` branch is active yet
- public Codespaces evaluation branch: `develop`

## Installed Extension Users

If you want to use the installed extension locally, start here.

Supported install surfaces:

- VS Code Marketplace listing:
  `https://marketplace.visualstudio.com/items?itemName=svelderrainruiz.vi-history-suite`
- exact released VSIX from GitHub release `v1.2.2`
- preview VSIX artifacts only when you intentionally want the next `develop`
  candidate instead of the current exact released line

Required local environment:

- Docker installed and running in the same session that launches VS Code
- Visual Studio Code
- a trusted Git repository containing an eligible LabVIEW VI

Not required:

- a fork of this repo
- GitHub Codespaces
- host LabVIEW

Before the first compare on a fresh machine, confirm Docker is ready:

```bash
docker version
docker info --format '{{.OSType}}'
```

If those checks fail, install or start Docker before expecting image
acquisition to begin.

## Local Use

1. Install the extension from the Marketplace or from the governed exact VSIX.
2. Install or start Docker, then confirm `docker info` works in the same
   session that will run VS Code.
3. Open a trusted Git repository containing an eligible LabVIEW VI.
4. Right-click the VI and choose `VI History`.
5. Select one commit checkbox.
6. Select a second distinct commit checkbox.
7. If the governed image is missing but Docker is ready, wait for first-use
   image acquisition.
8. Review the generated comparison report.

## Source Evaluation And Codespaces

Use this lane only when you want to evaluate the source repo, run a preview
candidate, or follow the maintained fork-owner procedures.

The least-invasive source-evaluation path is a Docker-capable devcontainer or
Codespace.

## Devcontainer Or Codespace Flow

1. Open the repo or your fork on `develop` in a devcontainer or Codespace.
2. Let `npm ci` complete.
3. Run `F5` to launch the extension host.
4. Open a tracked LabVIEW VI in a trusted Git repository.
5. Use the two-checkbox compare flow.

If you want the step-by-step fork-owner flow for the canonical public sample
repository and `resource/plugins/lv_icon.vi`, use:

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)

If you want the first-time generic public GitHub or GitLab repo flow, use:

- [Review Public LabVIEW VI Changes](Review-Public-LabVIEW-VI-Changes)

That generic bootstrap is intentionally limited to public
`https://github.com/...` and `https://gitlab.com/...` repository URLs.

If you need to refresh an existing Codespace after the first successful run,
use:

- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)

## Packaging A Preview VSIX

From the repo root:

```bash
npm run compile
npm run package -- --out /tmp/vi-history-suite-1.2.2-preview.vsix
```

Then install the resulting VSIX through VS Code.

The public repo also retains a package-preview workflow:

- `public-facade-package-preview.yml`

## Exact Release

The current exact public release line is `v1.2.2`.

Use the tagged public release when you need the governed released build rather
than a preview package.

## Public Smoke

The public Linux smoke lane is:

```bash
npm run public:smoke:linux
```

That smoke is intended to validate the public Docker product path rather than a
host-LabVIEW workflow.
