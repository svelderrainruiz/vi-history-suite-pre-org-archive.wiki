# Fork Codespace Quickstart

Use this only for the first successful run from your own fork.

For governed procedure review, start from a brand new fork and a brand new
Codespace instead of reusing an older one.

Use it when you want the easiest first proof without installing software on
your machine beyond what GitHub Codespaces provides.

This is the easiest fork-owner path because the product ships a helper command
for `ni/labview-icon-editor`, and that repo contains the canonical sample VI:

- repository: `ni/labview-icon-editor`
- target VI: `resource/plugins/lv_icon.vi`

If you want the separate manual example that proves the same public flow on a
different repo, use [Manual Actor Framework Clone](Manual-Actor-Framework-Clone).

If you want a first-time generic public GitHub or GitLab repo flow instead of
the helper-backed icon-editor path, use
[Clone Public Repo In Codespace](Clone-Public-Repo-In-Codespace).

## Preconditions

- you have a fork of `svelderrainruiz/vi-history-suite`
- your fork has GitHub Codespaces enabled
- your fork has a `develop` branch

If you are creating the fork now, clear GitHub's `Copy the main branch only`
checkbox so the fork keeps `develop`.

## Goal

End with a generated VI History comparison report for `lv_icon.vi` from inside
your fork-owned Codespace session.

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
   paste this exact command:

```bash
npm run public:fixture:icon-editor
```

This helper downloads the sample repository and places it at the visible
Codespace path `/workspaces/labview-icon-editor`.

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
/workspaces/labview-icon-editor
```

12. Trust the workspace if VS Code prompts for trust.
13. In the Explorer, open this file:

```text
resource/plugins/lv_icon.vi
```

14. Right-click `lv_icon.vi` and choose `VI History`.
15. In the VI History panel, select one commit checkbox.
16. Select a second distinct commit checkbox.

The second checkbox selection triggers comparison generation automatically.

17. Wait for first-use Docker image acquisition if the governed Linux image is
    not already present in the Codespace session.
18. Review the generated comparison report.

## What To Expect

- no host LabVIEW installation is required
- the first compare may take longer if the Docker image must be pulled
- the port `6010` dialog is expected in Codespaces; it is how the extension
  development host is opened in your browser
- the compare view should lead with selected/base commit facts before deeper
  runtime diagnostics

## If Something Looks Wrong

- rerun `npm run compile` in the `vi-history-suite` repo root
- confirm you are working in the second browser tab opened through the port
  `6010` dialog after `F5`
- confirm the opened folder is the cloned `labview-icon-editor` workspace, not
  the `vi-history-suite` repo itself
- if `VI History` does not appear when you right-click `lv_icon.vi`, confirm
  that you opened `/workspaces/labview-icon-editor`, not the `vi-history-suite`
  repo
- if you need to refresh the repos after this first-time setup, use
  [Refresh Codespace Repositories](Refresh-Codespace-Repositories)

## Related Pages

- [Install And Release](Install-And-Release)
- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)
- [Clone Public Repo In Codespace](Clone-Public-Repo-In-Codespace)
- [User Workflow](User-Workflow)
- [Current State](Current-State)
