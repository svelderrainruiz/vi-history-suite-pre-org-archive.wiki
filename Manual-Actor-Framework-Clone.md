# Manual Actor Framework Clone

Use this only for the first successful manual-clone run from your own fork.

For governed procedure review, start from a brand new fork and a brand new
Codespace instead of reusing an older one.

Use it when you want to evaluate VI History from your own fork-owned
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

If you are creating the fork now, clear GitHub's `Copy the main branch only`
checkbox so the fork keeps `develop`.

## Goal

End with a clean manual clone of `ni/actor-framework` inside the Codespace so
you can open that repo in the extension development host and inspect VI history
there.

## Procedure

1. If you are creating the fork now, open
   `https://github.com/svelderrainruiz/vi-history-suite`, click `Fork`, and
   clear `Copy the main branch only` before creating the fork.
2. Open your fork of `vi-history-suite` on GitHub in your browser.
3. Click `Code`. In the `Codespaces` section, click the `...` button
   (`Codespace repository configuration`), then click `New with options`.
4. In the Codespace options dialog:
   - branch: `develop`
   - machine type: `16-core`
   - if `16-core` is unavailable on your account, choose the largest machine
     GitHub offers you
   - click `Create codespace`
5. GitHub opens Visual Studio Code in your browser.
6. Wait for the message `Setting up remote connection: Building codespace` to
   disappear.
7. In the terminal that is already open at the bottom of the browser window,
   clone `ni/actor-framework` manually:

```bash
git clone --branch develop https://github.com/ni/actor-framework.git /workspaces/actor-framework
```

8. Press `F5` from the `vi-history-suite` Codespace window.
9. Watch the bottom-right corner of the browser window.

GitHub Codespaces may show this dialog:

- `Your application running on port 6010 is available. See all forwarded ports`

That dialog means GitHub Codespaces is forwarding the extension development
host out of the container. Use it to open or switch to the second browser tab
or window that runs the extension development host.

If that dialog does not appear, open the `Ports` tab in the bottom panel and
open forwarded port `6010` manually.

10. In the extension development host tab, click the top-left button with
    three stacked horizontal lines, then choose `File` -> `Open Folder...`.
11. Paste this exact folder path:

```text
/workspaces/actor-framework
```

12. Trust the workspace if VS Code prompts for trust.
13. Open a tracked LabVIEW VI that has at least two modifying commits.
14. Right-click that VI and choose `VI History`.
15. In the VI History panel, select one commit checkbox, then a second
    distinct commit checkbox to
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
- the port `6010` dialog is expected in Codespaces; it is how the extension
  development host is opened in your browser

## Related Pages

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [Clone Public Repo In Codespace](Clone-Public-Repo-In-Codespace)
- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)
- [User Workflow](User-Workflow)
- [Install And Release](Install-And-Release)
