# Fork Codespace Quickstart

Use this when you want to validate VI History from your own fork without
installing local tooling beyond GitHub Codespaces.

This quickstart uses the canonical public sample target:

- repository: `ni/labview-icon-editor`
- VI: `resource/plugins/lv_icon.vi`

## Preconditions

- you have a fork of `svelderrainruiz/vi-history-suite`
- your fork has GitHub Codespaces enabled
- you can create a Codespace from your fork's `main` branch

## Goal

End with a generated VI History comparison report for `lv_icon.vi` from inside
your fork-owned Codespace session.

## Procedure

1. Open your fork of `vi-history-suite` on GitHub.
2. Create or open a Codespace on your fork's `main` branch.
3. Wait for the repo post-create work to finish.

Expected first-use setup:

- Linux VS Code host packages are installed for the Codespace session
- `npm ci` completes in the repo root

4. From the repo root terminal, prepare the governed public sample repository:

```bash
npm run public:fixture:icon-editor
```

This clones `ni/labview-icon-editor` into:

```text
.cache/public-fixtures/labview-icon-editor
```

If you already have that clone and want the latest upstream `main`, use:

```bash
npm run public:fixture:icon-editor -- --refresh
```

5. Press `F5` from the `vi-history-suite` repo window to launch the extension
   development host.
6. In the extension development host window, open this folder:

```text
.cache/public-fixtures/labview-icon-editor
```

7. Trust the workspace if VS Code prompts for trust.
8. Open the file:

```text
resource/plugins/lv_icon.vi
```

9. Right-click `lv_icon.vi` and choose `VI History`.
10. In the history panel, select one commit checkbox.
11. Select a second distinct commit checkbox.

The second checkbox selection triggers comparison generation automatically.

12. Wait for first-use Docker image acquisition if the governed Linux image is
    not already present in the Codespace session.
13. Review the generated comparison report.

## What To Expect

- no host LabVIEW installation is required
- the first compare may take longer if the Docker image must be pulled
- the compare view should lead with selected/base commit facts before deeper
  runtime diagnostics

## If Something Looks Wrong

- rerun `npm run compile` in the `vi-history-suite` repo root
- rerun `npm run public:fixture:icon-editor -- --refresh` if you want a clean
  fast-forwarded `labview-icon-editor` clone
- confirm you opened the extension development host window, not only the source
  repo window
- confirm you opened `resource/plugins/lv_icon.vi` from the cloned
  `labview-icon-editor` workspace, not from the `vi-history-suite` repo itself

## Related Pages

- [Install And Release](Install-And-Release)
- [User Workflow](User-Workflow)
- [Current State](Current-State)
