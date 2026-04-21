# vi-history-suite

`vi-history-suite` is a Visual Studio Code extension for reviewing LabVIEW VI
history in Git repositories.

## Install The Extension

Use one of these install surfaces:

- install from the VS Code Extensions view
- run `code --install-extension svelderrainruiz.vi-history-suite`
- install the released VSIX when you intentionally need that exact package

## First-Time Setup

1. Open or restart VS Code once after installation.
2. Open an integrated terminal and run `vihs`.
3. If `vihs` is not available yet, run `VI History: Prepare Local Runtime Settings CLI` from the Command Palette, then run `vihs` again.
4. Choose the runtime you want to use, then confirm the LabVIEW year and bitness.
5. Run `vihs --validate`.

## Compare A VI

1. Open a trusted Git repository that contains a `.vi`, `.ctl`, or `.vit` file.
2. Right-click the file in the Explorer and choose `VI History`, or use the `VI History` button in the editor title when the file is open.
3. Select exactly two revisions with the checkbox column.
4. Review the compare preflight.
5. Choose `Compare`.

## Installed-User Help

- [Install And Release](Install-And-Release)
- [User Workflow](User-Workflow)
- [Comparison Reports And Dashboard Review](Comparison-Reports-And-Dashboard-Review)
- [Support And Troubleshooting](https://github.com/svelderrainruiz/vi-history-suite/blob/main/SUPPORT.md)

## Source Evaluation And Codespaces

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [Review Public LabVIEW VI Changes](Review-Public-LabVIEW-VI-Changes)
- [Refresh Codespace Repositories](Refresh-Codespace-Repositories)
