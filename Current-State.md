# Current State

This page summarizes the current public product shape for extension users and
public evaluators.

## Current Public Release

- burned exact public release line: `v1.0.2`
- current exact public release line: `v1.2.1`
- current published package line on `main`: `1.2.1`
- current VS Code Marketplace item:
  `https://marketplace.visualstudio.com/items?itemName=svelderrainruiz.vi-history-suite`
- current public candidate line on `develop`: `v1.2.2`

## Installed-User Contract

- comparison generation is Docker-only and x64-only in the installed extension
- the extension-user compare flow is checkbox-selected and repo-agnostic
- the installed compare path never falls back to host LabVIEW
- first use may pull the selected governed image
- on a fresh machine, install or start Docker and confirm `docker info` before
  expecting image acquisition to begin
- bundled documentation is version-matched to the installed extension

## Public Evaluation Surface

- the public repo default branch remains `main` for the latest exact released
  source
- public candidate evaluation happens on `develop`
- public Codespaces/devcontainer evaluation remains supported
- generic public bootstrap is intentionally limited to public
  `https://github.com/...` and `https://gitlab.com/...` repository URLs

## Audience Boundary

This public wiki is for installed users and public source evaluators.

It does not publish:

- private benchmark-control material
- maintainer-only host-review instructions
- internal authority release-control details
