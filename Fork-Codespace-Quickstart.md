# Fork Codespace Quickstart

Use this when you want the easiest first proof from your own fork without
installing local tooling beyond GitHub Codespaces.

This is the easier of the two fork-owner procedures because the product ships a
helper command for the sample repository:

- helper-backed repository: `ni/labview-icon-editor`
- target VI: `resource/plugins/lv_icon.vi`

If you specifically want the separate governed-family example that proves the
same flow on another repo, use [Manual Actor Framework Clone](Manual-Actor-Framework-Clone).

## Preconditions

- you have a fork of `svelderrainruiz/vi-history-suite`
- your fork has GitHub Codespaces enabled
- your fork has a `develop` branch

## Goal

End with a generated VI History comparison report for `lv_icon.vi` from inside
your fork-owned Codespace session.

## Procedure

1. Open your fork of `vi-history-suite` on GitHub in your browser.
2. Click `Code`, then `Codespaces`, then `New with options`.
3. In the Codespace options dialog:
   - choose branch `develop`
   - choose the `16-core` machine type
   - if `16-core` is unavailable on your account, choose the largest machine
     type GitHub offers you
   - click `Create codespace`
4. GitHub opens browser-based Visual Studio Code.

Expected browser message while the Codespace is starting:

- `Setting up remote connection: Building codespace`

Wait until that message disappears and the startup terminal finishes the first
setup. The first setup installs Linux host packages and runs `npm ci`
automatically.

5. In the terminal that is already open at the bottom of the browser window,
   paste this exact command:

```bash
npm run public:fixture:icon-editor
```

This helper downloads the sample repository for you, repairs older shallow
clones if needed, and places the sample repo in a visible sibling folder.

If you already ran it before and want the latest upstream `develop`, use:

```bash
npm run public:fixture:icon-editor -- --refresh
```

6. Press `F5` from the `vi-history-suite` Codespace window.
7. A second browser tab or window opens.

That second browser tab is the extension development host. Use that second tab
for the remaining steps.

8. In the extension development host tab, choose `File` -> `Open Folder...`.
9. Paste this folder path:

```text
/workspaces/labview-icon-editor
```

If that path does not exist on your machine, go back to the original Codespace
tab and run this command:

```bash
pwd
```

Then replace `/workspaces` with the path root that `pwd` printed.

10. Trust the workspace if VS Code prompts for trust.
11. In the Explorer, open:

```text
resource/plugins/lv_icon.vi
```

12. Right-click `lv_icon.vi` and choose `VI History`.
13. In the history panel, select one commit checkbox.
14. Select a second distinct commit checkbox.

The second checkbox selection triggers comparison generation automatically.

15. Wait for first-use Docker image acquisition if the governed Linux image is
    not already present in the Codespace session.
16. Review the generated comparison report.

## What To Expect

- no host LabVIEW installation is required
- the first compare may take longer if the Docker image must be pulled
- the compare view should lead with selected/base commit facts before deeper
  runtime diagnostics
- if your browser VS Code profile already has the Vitest extension installed,
  you may see an unrelated Vitest popup; close it and continue without
  installing anything for VI History

## If Something Looks Wrong

- rerun `npm run compile` in the `vi-history-suite` repo root
- rerun `npm run public:fixture:icon-editor -- --refresh` if you want a clean
  fast-forwarded `labview-icon-editor` clone on upstream `develop`
- confirm you are working in the second browser tab that opened after `F5`
- confirm the opened folder is the cloned `labview-icon-editor` workspace, not
  the `vi-history-suite` repo itself
- if you still see a `Vitest not found` popup in a fresh Codespace, close it
  and continue with the LabVIEW steps above; it is not part of the VI History
  workflow

## Related Pages

- [Install And Release](Install-And-Release)
- [User Workflow](User-Workflow)
- [Current State](Current-State)
