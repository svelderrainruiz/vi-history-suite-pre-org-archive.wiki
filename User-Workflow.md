# User Workflow

## Preconditions

The shipped extension-user workflow assumes:

- the extension is installed from the VS Code Marketplace, the current exact
  released VSIX, or a preview VSIX when you intentionally want the next
  candidate
- the workspace is trusted
- the target file is a tracked LabVIEW VI in a Git repository
- at least two commits modify that VI
- for the exact released `main` path: Docker is installed and running on the
  current host, and `docker info` succeeds in the same session that launched
  VS Code
- for the maintained public `develop` candidate: the provider, LabVIEW year,
  and bitness are set through the published Windows PowerShell bootstrap or a
  later `vihs` run
- if VS Code was already open when the bootstrap or `vihs` changed settings,
  reload or restart the window only if the session still shows stale provider
  or runtime facts before compare preflight is trusted

## Compare Flow

1. Right-click an eligible VI and choose `VI History`.
2. Review the retained commit chronology in the panel.
3. Select exactly two retained revisions with the commit checkboxes.
4. Review the explicit compare preflight section for the exact selected/base
   pair and runtime facts.
5. Choose `Compare`.

Current compare truth:

- a retained two-commit window is enough to use VI History
- the newer selected commit becomes the comparison `selected` side
- the older selected commit becomes the comparison `base` side
- the oldest retained row can still be selected as the older/base side
- compare does not auto-run when the second distinct commit is selected

## Runtime Policy

The installed extension now has one exact released path plus one maintained
public candidate path:

- exact released `main` / Marketplace `1.2.2`: Docker-only and x64-only
- maintained public `develop` candidate: host-default Windows local
  `LabVIEWCLI` plus one bounded expert Docker provider selected through the
  published bootstrap and later `vihs`

Candidate runtime rules:

- Windows defaults to local `LabVIEWCLI` when the persisted provider is absent
- Docker remains a bounded expert provider selected through the published
  bootstrap or a later `vihs` run
- `viHistorySuite.labviewVersion` and `viHistorySuite.labviewBitness` are
  required across both provider classes
- `vihs --validate` exposes whether the current bundle is `ready`,
  `needs-image-acquisition`, or blocked
- if the selected Docker image is missing, the extension pulls it before
  compare execution
- Docker `x86` is unsupported and fails closed with host-or-`x64` guidance
- if the chosen provider bundle is blocked, compare stops with next-step
  guidance instead of degrading into unsupported VI text diff behavior

## Comparison View

The compare surface leads with retained commit facts instead of runtime detail:

- selected commit hash
- base commit hash
- date
- author
- subject

Runtime diagnostics remain retained separately as evidence; they do not lead
the main compare reading surface.

## Repo Scope

The primary shipped compare workflow is repo-agnostic.

- any trusted Git repository with a tracked LabVIEW VI and enough history can
  use the explicit compare-preflight flow
- deeper benchmark, maintainer review, and control-plane evidence remain
  separate from the public extension-user workflow
