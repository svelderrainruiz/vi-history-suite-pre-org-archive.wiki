# Install And Release

## Version Line

- first retained exact-version release: `v0.2.0`
- current development baseline: `1.0.0`

The public GitHub repo is now the source-facing product surface for the next
governed exact-version line.

The public product is still consumed primarily through preview VSIX artifacts
until a later exact-version release is tagged.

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

## Packaging A Preview VSIX

From the repo root:

```bash
npm run compile
npm run package -- --out /tmp/vi-history-suite-1.0.0-preview.vsix
```

Then install the resulting VSIX through VS Code.

The public repo also retains a package-preview workflow:

- `public-facade-package-preview.yml`

## Public Smoke

The public Linux smoke lane is:

```bash
npm run public:smoke:linux
```

That smoke is intended to validate the public Docker product path rather than a
host-LabVIEW workflow.
