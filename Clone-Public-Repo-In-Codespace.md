# Clone Public Repo In Codespace

Use this only for the first successful generic public-repo run from your own
fork.

For governed procedure review, start from a brand new fork and a brand new
Codespace instead of reusing an older one.

Use it when you want to evaluate VI History from your fork-owned Codespace on
any public GitHub or public GitLab repository, not just the helper-backed
`ni/labview-icon-editor` sample.

This page is intentionally generic:

- the canonical easiest first proof remains
  [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- this page is for other public repos such as
  `hampel-soft/open-source/hse-logger` and `crossrulz/SerialPortNuggets`

## Preconditions

- you have a fork of `svelderrainruiz/vi-history-suite`
- your fork has GitHub Codespaces enabled
- your fork has a `develop` branch

If you are creating the fork now, clear GitHub's `Copy the main branch only`
checkbox so the fork keeps `develop`.

## Goal

End with a public GitHub or GitLab repo cloned into your Codespace, opened in
the extension development host, and ready for VI History review.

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
   run one of these commands or replace the repo URL with your own public
   GitHub or GitLab repo:

```bash
npm run public:repo:clone -- --repo-url https://gitlab.com/hampel-soft/open-source/hse-logger.git
```

```bash
npm run public:repo:clone -- --repo-url https://github.com/crossrulz/SerialPortNuggets.git
```

If you want a specific branch instead of the repo's default branch, add
`--branch <branch-name>`:

```bash
npm run public:repo:clone -- --repo-url https://github.com/crossrulz/SerialPortNuggets.git --branch <branch-name>
```

When `--branch` is omitted, the command resolves the remote default branch.
That is why the same command works for public repos that use `main`, `master`,
or another default branch.

The clone stays visible in the Codespace:

- `hse-logger` becomes `/workspaces/hse-logger`
- `SerialPortNuggets` becomes `/workspaces/SerialPortNuggets`

The command also prints the exact next `Open Folder...` step.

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
11. Paste the exact folder path for the repo you cloned. For the example
    commands above, that is:

```text
/workspaces/hse-logger
```

or:

```text
/workspaces/SerialPortNuggets
```

12. Trust the workspace if VS Code prompts for trust.
13. In the Explorer, open a tracked LabVIEW VI that has at least two modifying
    commits.
14. Right-click that VI and choose `VI History`.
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
- the generic clone command refuses to reuse a dirty or mismatched clone, so
  it fails loudly instead of hiding stale repo state

## If Something Looks Wrong

- rerun `npm run compile` in the `vi-history-suite` repo root
- confirm you are working in the second browser tab opened through the port
  `6010` dialog after `F5`
- confirm the opened folder is the cloned public repo, not the
  `vi-history-suite` repo itself
- if `VI History` does not appear when you right-click a VI, confirm the file
  is tracked in Git and has at least two modifying commits
- if you need to refresh this clone after the first successful run, use
  [Refresh Codespace Repositories](Refresh-Codespace-Repositories)

## Related Pages

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)
- [Manual Actor Framework Clone](Manual-Actor-Framework-Clone)
- [Install And Release](Install-And-Release)
