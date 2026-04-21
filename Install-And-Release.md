# Install And Release

## Version Line

- retained exact-version releases: `v0.2.0`, `v1.0.0`, `v1.0.1`, `v1.0.2`, `v1.0.3`, `v1.0.4`, `v1.0.5`, `v1.0.6`, `v1.1.0`, `v1.2.0`, `v1.2.1`, `v1.2.2`
- burned exact-version line: `v1.0.2`
- current exact-version line: `v1.2.2`
- current published package line on `main`: `1.2.2`
- current develop package line on `develop`: `1.3.0`
- active public candidate line on `develop`: `v1.3.0`
- no `release/1.3.0` branch is active yet
- public Codespaces evaluation branch: `develop`

## Installed Extension Users

If you want to use the installed extension locally, start here.

Supported install surfaces:

- VS Code Marketplace listing:
  `https://marketplace.visualstudio.com/items?itemName=svelderrainruiz.vi-history-suite`
- exact released VSIX from GitHub release `v1.2.2`
- preview VSIX artifacts only when you intentionally want the next `develop`
  candidate instead of the current exact released line

The public runtime contract is intentionally split:

- exact released `main` / Marketplace `1.2.2`: Docker-only and x64-only
- maintained public `develop` candidate: host-default Windows local
  `LabVIEWCLI` plus one bounded expert Docker provider selected through the
  published Windows PowerShell bootstrap surface and later `vihs`

Required local environment:

- Visual Studio Code
- a trusted Git repository containing an eligible LabVIEW VI
- for the exact released Docker-only route: Docker installed and running in the
  same session that launches VS Code
- for the maintained public candidate host route: one local Windows LabVIEW
  installation plus one matching `LabVIEWCLI` surface for the requested
  version and bitness

Not required:

- a fork of this repo
- GitHub Codespaces
- for the exact released Docker-only route: host LabVIEW

Before the first compare on the maintained public candidate, confirm the
runtime bundle is ready:

```bash
irm https://gitlab.com/svelderrainruiz/vi-history-suite/-/raw/develop/scripts/install-vihs-extension.ps1 | iex
vihs
vihs --validate
```

If you are using Docker, also confirm:

```bash
docker version
docker info --format '{{.OSType}}'
```

If those checks fail, correct provider, version, bitness, or Docker readiness
before expecting Compare to run.

## Local Use

1. Install the extension from the Marketplace, from the exact released VSIX,
   or from a candidate build when you intentionally want the next line.
2. On the maintained public candidate, run the published Windows PowerShell
   bootstrap
   `irm https://gitlab.com/svelderrainruiz/vi-history-suite/-/raw/develop/scripts/install-vihs-extension.ps1 | iex`.
3. Keep or change provider, LabVIEW year, and bitness through that bootstrap
   or a later `vihs` run.
4. If VS Code was already open when the bootstrap or `vihs` changed settings,
   reload or restart the window only if the session still shows stale
   provider or runtime facts.
5. Run `vihs --validate`.
6. Open a trusted Git repository containing an eligible LabVIEW VI.
7. Right-click the VI and choose `VI History`.
8. Select exactly two retained revisions with the commit checkboxes.
9. Review the explicit compare preflight section.
10. Choose `Compare`.
11. If Docker is selected and the governed image is not already present but
    Docker is ready, wait for first-use image acquisition.
12. Review the generated comparison report or the retained blocked/runtime
    facts.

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
5. Use the explicit compare-preflight workflow.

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
npm run package -- --out /tmp/vi-history-suite-1.3.0-preview.vsix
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

That smoke validates the public Linux development path. It does not prove the
Windows local `LabVIEWCLI` installed-user candidate route.
