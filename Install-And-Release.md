# Install And Release

## Version Line

- retained exact-version releases: `v0.2.0`, `v1.0.0`, `v1.0.1`, `v1.0.2`, `v1.0.3`, `v1.0.4`, `v1.0.5`, `v1.0.6`, `v1.1.0`
- burned exact-version line: `v1.0.2`
- current exact-version line: `v1.1.0`
- current published package line on `main`: `1.1.0`
- current develop package line on `develop`: `1.2.0`
- active exact release candidate line on `develop`: `v1.2.0`
- no `release/1.2.0` branch is active yet
- public Codespaces evaluation branch: `develop`

The public GitHub repo is now the source-facing product surface for the current
governed exact-version line.

The public product can now be consumed through the tagged `v1.1.0` exact
release or through preview VSIX artifacts when you want the next `develop`
candidate.

## Quick Evaluation

The least-invasive public evaluation path is a Docker-capable devcontainer or
Codespace.

Expected environment:

- Docker available in the session
- Node.js available through the repo toolchain
- Visual Studio Code extension-host support

The repo ships:

- `.devcontainer/devcontainer.json`
- `.vscode/launch.json`
- `.vscode/tasks.json`
- `.vscode/extensions.json`

## Devcontainer Or Codespace Flow

1. Open the repo in a devcontainer or Codespace.
2. Let `npm ci` complete.
3. Run `F5` to launch the extension host.
4. Open a tracked LabVIEW VI in a trusted Git repository.
5. Use the two-checkbox compare flow.

If you want the step-by-step fork-owner flow for the canonical public sample
repository and `resource/plugins/lv_icon.vi`, use:

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)

If you want the first-time generic public GitHub or GitLab repo flow, use:

- [Clone Public Repo In Codespace](Clone-Public-Repo-In-Codespace)

If you need to refresh an existing Codespace after the first successful run,
use:

- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)

If you want the separate manual-clone path for `ni/actor-framework`, use:

- [Manual Actor Framework Clone](Manual-Actor-Framework-Clone)

## Packaging A Preview VSIX

From the repo root:

```bash
npm run compile
npm run package -- --out /tmp/vi-history-suite-1.2.0-preview.vsix
```

Then install the resulting VSIX through VS Code.

The public repo also retains a package-preview workflow:

- `public-facade-package-preview.yml`

## Exact Release

The current exact public release line is `v1.1.0`.

Use the tagged public release when you need the governed released build rather
than a preview package.

## Public Smoke

The public Linux smoke lane is:

```bash
npm run public:smoke:linux
```

That smoke is intended to validate the public Docker product path rather than a
host-LabVIEW workflow.
