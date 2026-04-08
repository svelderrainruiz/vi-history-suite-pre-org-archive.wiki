# Comparison Reports And Dashboard Review

`vi-history-suite` treats a comparison report as retained review evidence for one
exact pair of commits.

## Exact Compare Flow

- use the checkbox column in the history panel
- select the first retained revision you want to compare
- select the second retained revision and the extension starts the compare
  automatically
- the newer selected revision becomes `selected`
- the older selected revision becomes `base`
- the oldest retained revision is still valid as the older/base side of a pair

There is no separate extension-user dashboard or decision-record step after the
second checkbox selection.

## What The Report Shows

The embedded compare view leads with a white `Comparison context` block that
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

- compare progress stays visible while the action runs
- image acquisition progress is shown when the selected Docker image must be
  pulled first
- cancellation is honored instead of opening a late result after you cancel
- trusted workspaces are required for compare generation
- if Docker is not installed yet or not running yet, the action stops before
  image acquisition and tells you to install or start Docker first

## Public Product Boundary

The installed extension compare path is Docker-only and x64-only.

- on Windows, the current Docker daemon engine selects the governed Windows or
  Linux image
- on Linux hosts, the governed Linux image is used
- if Docker is not installed yet, not running yet, or the governed image
  cannot be acquired, the extension stops and tells you what to fix
