# Fork Codespace Quickstart

Use this when you want the easiest first proof from your own fork without
installing software on your machine beyond what GitHub Codespaces provides.

This is the easiest fork-owner path because the product ships a helper command
for `ni/labview-icon-editor`, and that repo contains the canonical sample VI:

- repository: `ni/labview-icon-editor`
- target VI: `resource/plugins/lv_icon.vi`

If you want the separate manual example that proves the same public flow on a
different repo, use [Manual Actor Framework Clone](Manual-Actor-Framework-Clone).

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
   - branch: `develop`
   - machine type: `16-core`
   - if `16-core` is unavailable on your account, choose the largest machine
     GitHub offers you
   - click `Create codespace`
4. GitHub opens Visual Studio Code in your browser.
5. Wait for the message `Setting up remote connection: Building codespace` to
   disappear.
6. Wait for the terminal at the bottom of the browser window to finish the
   first automatic setup. That setup runs `npm ci` and the Linux host bootstrap
   for you.
7. If a popup says `Vitest not found in "vi-history-suite" folder`, close the
   popup and continue. Do not install anything for that popup. It is not part
   of the VI History workflow.
8. In the terminal that is already open at the bottom of the browser window,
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

9. Press `F5` from the `vi-history-suite` Codespace window.
10. A second browser tab or window opens.

That second browser tab is the extension development host. Use that second tab
for the remaining steps.

11. In the extension development host tab, choose `File` -> `Open Folder...`.
12. Paste this exact folder path:

```text
/workspaces/labview-icon-editor
```

13. Trust the workspace if VS Code prompts for trust.
14. In the Explorer, open this file:

```text
resource/plugins/lv_icon.vi
```

15. Right-click `lv_icon.vi` and choose `VI History`.
16. In the history panel, select one commit checkbox.
17. Select a second distinct commit checkbox.

The second checkbox selection triggers comparison generation automatically.

18. Wait for first-use Docker image acquisition if the governed Linux image is
    not already present in the Codespace session.
19. Review the generated comparison report.

## What To Expect

- no host LabVIEW installation is required
- the first compare may take longer if the Docker image must be pulled
- the compare view should lead with selected/base commit facts before deeper
  runtime diagnostics
- if a `Vitest not found` popup appears, close it and continue without
  installing anything for VI History

## If Something Looks Wrong

- rerun `npm run compile` in the `vi-history-suite` repo root
- rerun `npm run public:fixture:icon-editor -- --refresh` if you want a clean
  fast-forwarded `labview-icon-editor` clone on upstream `develop`
- confirm you are working in the second browser tab that opened after `F5`
- confirm the opened folder is the cloned `labview-icon-editor` workspace, not
  the `vi-history-suite` repo itself
- if `VI History` does not appear when you right-click `lv_icon.vi`, confirm
  that you opened `/workspaces/labview-icon-editor`, not the `vi-history-suite`
  repo, and confirm that the helper clone completed on upstream `develop`
- if you still see a `Vitest not found` popup in a fresh Codespace, close it
  and continue with the LabVIEW steps above; it is not part of the VI History
  workflow

## Related Pages

- [Install And Release](Install-And-Release)
- [User Workflow](User-Workflow)
- [Current State](Current-State)
