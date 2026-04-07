# Manual Actor Framework Clone

Use this when you want to evaluate VI History from your own fork-owned
Codespace against `ni/actor-framework`.

This page is intentionally manual.

- `ni/labview-icon-editor` is the easier first path because VI History ships a
  helper command for it
- `ni/actor-framework` is the separate manual example that proves the public
  workflow is not limited to the helper-backed icon-editor path

## Preconditions

- you have a fork of `svelderrainruiz/vi-history-suite`
- your fork has GitHub Codespaces enabled
- your fork has a `develop` branch

## Goal

End with a clean manual clone of `ni/actor-framework` inside the Codespace so
you can open that repo in the extension development host and inspect VI history
there.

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
   first automatic setup.
7. If a popup says `Vitest not found in "vi-history-suite" folder`, close the
   popup and continue. Do not install anything for that popup.
8. In the terminal that is already open at the bottom of the browser window,
   clone `ni/actor-framework` manually:

```bash
git clone --branch develop https://github.com/ni/actor-framework.git /workspaces/actor-framework
```

If the clone already exists and you want the latest upstream `develop`, use:

```bash
git -C /workspaces/actor-framework fetch origin develop
git -C /workspaces/actor-framework checkout develop
git -C /workspaces/actor-framework merge --ff-only origin/develop
```

9. Press `F5` from the `vi-history-suite` Codespace window.
10. A second browser tab or window opens.

That second browser tab is the extension development host. Use that second tab
for the remaining steps.

11. In the extension development host tab, choose `File` -> `Open Folder...`.
12. Paste this exact folder path:

```text
/workspaces/actor-framework
```

13. Trust the workspace if VS Code prompts for trust.
14. Open a tracked LabVIEW VI that has at least two modifying commits.
15. Right-click that VI and choose `VI History`.
16. Select one commit checkbox, then a second distinct commit checkbox to
    generate the comparison report automatically.

## Notes

- this path is manual on purpose, so future fork owners can reproduce it
  without waiting for a dedicated helper command
- `ni/labview-icon-editor` remains the easier first proof because the repo
  ships a helper for it; `ni/actor-framework` is the separate manual example
  that proves the same public flow is not limited to the helper-backed sample
- the extension's core two-commit compare flow is repo-agnostic, while deeper
  benchmark and maintainer-review evidence remain governed separately
- first use may still pull the governed Docker image if it is missing in the
  Codespace session
- if a `Vitest not found` popup appears, close it and continue without
  installing anything for VI History

## Related Pages

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [User Workflow](User-Workflow)
- [Install And Release](Install-And-Release)
