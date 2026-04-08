# User Workflow

## Preconditions

The shipped extension-user workflow assumes:

- the extension is installed from the VS Code Marketplace, the current exact
  released VSIX, or a preview VSIX when you intentionally want the next
  candidate
- the workspace is trusted
- the target file is a tracked LabVIEW VI in a Git repository
- at least two commits modify that VI
- before the first compare, Docker is installed and running on the current host
- before the first compare, `docker info` succeeds in the same session that
  launched VS Code

If Docker is not installed yet or not running yet, install or start it first,
then rerun the compare flow.

## Compare Flow

1. Right-click an eligible VI and choose `VI History`.
2. Review the retained commit chronology in the panel.
3. Select one commit checkbox.
4. Select a second distinct commit checkbox.
5. The second checkbox selection triggers comparison generation automatically.

Current compare truth:

- a retained two-commit window is enough to use VI History
- the newer selected commit becomes the comparison `selected` side
- the older selected commit becomes the comparison `base` side
- the oldest retained row can still be selected as the older/base side

## Runtime Policy

The installed extension uses one Docker-only compare contract.

- the extension no longer asks users to choose host-native versus Docker mode
- compare generation is constrained to governed x64 container surfaces
- on Windows, the current Docker daemon engine selects the governed Windows or
  governed Linux image
- on Linux hosts, the governed Linux image is the compare surface
- if the selected image is missing, the extension pulls it before runtime launch
- if Docker is not installed yet, not running yet, or the selected image
  cannot be acquired, the extension stops with next-step guidance

## Comparison View

When a checkbox-selected pair is generated, the compare surface leads with
commit facts instead of runtime detail:

- selected/base commit hash
- date
- author
- subject

Runtime diagnostics remain retained separately as evidence; they do not lead
the main compare reading surface.

## Repo Scope

The primary shipped compare workflow is repo-agnostic.

- any trusted Git repository with a tracked LabVIEW VI and enough history can
  use the checkbox-selected compare flow
- deeper benchmark, maintainer review, and control-plane evidence remain
  separate from the public extension-user workflow
