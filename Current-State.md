# Current State

This page summarizes the public extension-user product shape.

## Active Public Contract

- comparison generation is Docker-only and x64-only in the installed extension
- the extension-user compare flow is checkbox-selected and repo-agnostic
- on Windows, the current Docker daemon engine selects the governed Windows or
  Linux image
- on Linux hosts, the governed Linux image is used
- the extension never falls back to host LabVIEW on the installed compare path

## User-Facing Behavior

- the burned exact public release line is `v1.0.2`
- the current exact public release line is `v1.0.3`
- first use may pull the selected governed image
- progress remains visible during image acquisition and compare execution
- the compare view foregrounds selected/base commit facts
- bundled documentation is version-matched to the installed extension

## Public Development Surface

- the public repo is now the actual source-facing product surface
- the public repo is expected to support devcontainer/Codespaces evaluation
- fork-owner Codespaces use the public `develop` branch
- preview VSIX packaging remains available from the repo
- the public repo now retains a package-preview workflow in addition to the
  Linux smoke lane
- Marketplace publishing is not yet the active public distribution path

## Audience Boundary

This public wiki is for extension users and contributors.

It does not publish:

- private benchmark-control material
- maintainer-only host-review instructions
- internal control-plane or release-gate details
