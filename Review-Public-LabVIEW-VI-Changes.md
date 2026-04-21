# Review Public LabVIEW VI Changes

Use this reference manual when you want to review the changes of a LabVIEW VI
between two commits on a public GitHub or public GitLab repository from a
Codespace created on your own fork of `vi-history-suite`.

Use this page from a brand-new fork and a brand-new Codespace.

This is the canonical first-time reference manual for the generic public-repo
path.

If you only want the easiest first proof on the canonical sample
`resource/plugins/lv_icon.vi`, use
[Fork Codespace Quickstart](Fork-Codespace-Quickstart) instead.

If your fork only contains `main` and does not contain `develop`, delete that
fork and create it again. When you recreate it, clear GitHub's
`Copy the main branch only` checkbox so the fork keeps `develop`.

## Goal

End with a public GitHub or GitLab repository opened in the extension
development host so you can right-click a tracked LabVIEW VI and choose
`VI History`.

## Start A Brand-New Codespace

1. Open your fork of `vi-history-suite` on GitHub in your browser.
2. Click `Code`.
3. In the `Codespaces` section, click the `...` button
   (`Codespace repository configuration`), then click `New with options`.
4. In the Codespace options dialog:
   - branch: `develop`
   - machine type: `16-core`
   - `16-core` is the supported first-time machine for this path
   - if `16-core` is unavailable on your account, choose the largest machine
     GitHub offers you and treat it as best-effort instead of equivalent
     support
5. Click `Create codespace`.
6. GitHub opens Visual Studio Code in your browser.
7. Wait for `Setting up remote connection: Building codespace` to disappear.

## Clone A Public Repo

If this is a brand-new Codespace and you have not cloned a public repo yet,
start with the interactive command:

```bash
npm run public:repo:clone
```

Paste the public GitHub or GitLab repo URL when prompted.

Only public `https://github.com/...` and `https://gitlab.com/...` repo URLs are
supported.

If you press `Esc`, the prompt stops and the command tells you to use the
canonical helper-backed sample instead:

```bash
npm run public:fixture:icon-editor
```

If you prefer a non-interactive command, use this template and replace the URL
with your own public repo:

```bash
npm run public:repo:clone -- --repo-url https://github.com/<owner>/<repo>.git
```

If you need a specific branch, add `--branch <branch-name>`. Otherwise omit
`--branch` and let the command resolve the repo's remote default branch
automatically.

Examples:

- GitLab example repo from [Hampel Software Engineering](https://hampel-soft.com/):

```bash
npm run public:repo:clone -- --repo-url https://gitlab.com/hampel-soft/open-source/hse-logger.git
```

- GitHub example repo:

```bash
npm run public:repo:clone -- --repo-url https://github.com/crossrulz/SerialPortNuggets.git
```

The clone stays visible in your Codespace:

- `hse-logger` becomes `/workspaces/hse-logger`
- `SerialPortNuggets` becomes `/workspaces/SerialPortNuggets`

The command also prints the exact next `Open Folder...` step. Use the printed
path instead of guessing or opening the top of `/workspaces`.

## Open The Extension Host

1. In the original `vi-history-suite` Codespace window, press `F5`.
2. Watch the bottom-right corner of the browser window.

GitHub Codespaces may show this dialog:

- `Your application running on port 6010 is available. See all forwarded ports`

That dialog means GitHub Codespaces is forwarding the extension development
host from inside the container into your browser. Use it to open or switch to
the second browser tab or window that runs the extension development host.

If that dialog does not appear, open the `Ports` tab in the bottom panel and
open forwarded port `6010` manually.

## Open The Cloned Repo

1. In the extension development host tab, click the top-left button with three
   stacked horizontal lines.
2. Choose `File` -> `Open Folder...`.
3. Paste the exact folder path the clone command printed for the repo you
   cloned, for example:

```text
/workspaces/hse-logger
```

or:

```text
/workspaces/SerialPortNuggets
```

4. Trust the workspace if VS Code prompts for trust.

## Open A VI With Multiple Commits

For the documented example repos, use one of these files:

- `hse-logger`: `Examples/Logging with Helper-VIs.vi`
- `SerialPortNuggets`: `ASCII/Terminals/ASCII Command-Response.vi`

Then:

1. Right-click the VI.
2. Choose `VI History`.
3. In the `VI History` panel, select exactly two retained revisions with the
   commit checkboxes.
4. Review the explicit compare preflight section for the exact selected/base
   pair.
5. Choose `Compare`.

## What To Expect

- no host LabVIEW installation is required
- the first compare may take longer if the governed Docker image must be
  pulled
- the port `6010` dialog is expected in Codespaces; it is how the extension
  development host is opened in your browser
- the generic clone command fails loudly if it finds a dirty or mismatched
  existing clone

## Troubleshooting

- If your fork does not contain `develop`, delete the fork and create it again
  with `Copy the main branch only` cleared.
- If `VI History` does not appear, confirm you pressed `F5` and are working in
  the second browser tab or window opened through port `6010`.
- If `VI History` does not appear, confirm the opened folder is the cloned
  repo, not `/workspaces/vi-history-suite`.
- If `VI History` does not appear, confirm you right-clicked a tracked `.vi`
  file and not a different file type.
- Codespaces already runs `npm ci` on create and `npm run compile` on start.
  Only if Codespace setup was interrupted or the extension host looks stale,
  rerun `npm run compile` in the `vi-history-suite` repo root.
- If you already completed the first-time setup and only need to update your
  fork or cloned repos, use
  [Refresh Codespace Repositories](Refresh-Codespace-Repositories).

## Related Pages

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)
- [Install And Release](Install-And-Release)
