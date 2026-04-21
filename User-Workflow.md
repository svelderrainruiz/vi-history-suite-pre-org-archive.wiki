# User Workflow

## Before You Start

The extension-user workflow assumes:

- the extension is installed from the VS Code Marketplace, from `code --install-extension`, or from a VSIX
- the workspace is trusted
- the target file is a tracked LabVIEW VI in a Git repository
- at least two commits modify that VI
- the runtime has been selected with `vihs`
- `vihs --validate` has been run at least once on the current machine
- if Docker is selected, `docker info` succeeds in the same session that launched VS Code

## Compare Flow

1. Right-click an eligible VI and choose `VI History`, or use the `VI History` button in the editor title when the file is open.
2. Review the retained commit chronology in the panel.
3. Select exactly two retained revisions with the checkbox column.
4. Review the explicit compare preflight section for the exact selected/base pair and runtime facts.
5. Choose `Compare`.

Current compare truth:

- a retained two-commit window is enough to use VI History
- the newer selected commit becomes the comparison `selected` side
- the older selected commit becomes the comparison `base` side
- the oldest retained row can still be selected as the older/base side
- compare does not auto-run when the second distinct commit is selected

## Runtime Policy

- Windows defaults to local `LabVIEWCLI`
- Docker remains a bounded expert provider
- `viHistorySuite.labviewVersion` and `viHistorySuite.labviewBitness` stay explicit across both provider classes
- `vihs --validate` exposes whether the current bundle is `ready`, `needs-image-acquisition`, or blocked
- if the selected Docker image is missing, the extension pulls it before compare execution
- Docker `x86` is unsupported and fails closed with host-or-`x64` guidance
- if the chosen provider bundle is blocked, compare stops with next-step guidance instead of degrading into unsupported VI text diff behavior

## Comparison View

The compare surface leads with retained commit facts instead of runtime detail:

- selected commit hash
- base commit hash
- date
- author
- subject

Runtime diagnostics remain retained separately as evidence; they do not lead
the main compare reading surface.
