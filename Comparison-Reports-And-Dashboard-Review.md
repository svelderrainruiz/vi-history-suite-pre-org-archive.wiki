# Comparison Reports And Dashboard Review

`vi-history-suite` treats a comparison report as retained review evidence for
one exact pair of commits.

## Exact Compare Flow

- use the checkbox column in the history panel
- select exactly two retained revisions
- review the explicit compare preflight section for the exact selected/base
  pair plus runtime facts
- choose `Compare`
- the newer selected revision becomes `selected`
- the older selected revision becomes `base`
- the oldest retained revision is still valid as the older/base side of a pair

There is no auto-run compare trigger on the second checkbox selection.

## What The Report Shows

The compare surface leads with a white `Comparison context` block that
foregrounds:

- selected commit hash
- base commit hash
- date
- author
- subject

That keeps the commit facts visible first on the same white background as the
NI comparison report.

## Retained Review Behavior

The extension keeps comparison review state instead of treating reports as
throwaway output.

- generated comparison packets and metadata are retained
- if retained evidence already exists, the extension opens that retained compare
- if retained evidence is missing or unusable, the extension fails closed and
  tells you the next action instead of silently degrading into unsupported VI
  text diff behavior

## Progress, Cancellation, And Trust

- compare preflight stays explicit before compare is allowed
- compare progress stays visible while the action runs
- image acquisition progress is shown when the selected Docker image must be
  pulled first
- cancellation is honored instead of opening a late result after you cancel
- trusted workspaces are required for compare generation
- if the chosen provider bundle is blocked, the action stops with next-step
  guidance before compare execution

## Public Product Boundary

The public installed contract is intentionally split:

- exact released `main` / Marketplace `1.2.2`: Docker-only and x64-only
- maintained public `develop` candidate: host-default Windows local
  `LabVIEWCLI` plus one bounded expert Docker provider selected through the
  generated settings CLI

Candidate runtime rules:

- Windows defaults to local `LabVIEWCLI` when the persisted provider is absent
- Docker remains a bounded expert provider selected through the generated CLI
- Docker `x86` is unsupported and fails closed with host-or-`x64` guidance
- if Docker is selected and the governed image is missing, first use pulls it
  with visible progress
- if the chosen provider bundle is blocked, compare stops and tells you what to
  fix
