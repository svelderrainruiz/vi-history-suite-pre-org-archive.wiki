# Refresh Codespace Repositories

Use this only after you already completed one of the first-time Codespace
procedures.

This page keeps the first-time procedures atomic by separating refresh steps
from initial setup.

## Refresh Your Fork Checkout

Run these commands in the Codespace terminal to fast-forward your fork checkout
to the latest `develop` commit on your fork:

```bash
git -C /workspaces/vi-history-suite fetch origin develop
git -C /workspaces/vi-history-suite checkout develop
git -C /workspaces/vi-history-suite merge --ff-only origin/develop
```

## Refresh The Helper-Backed Icon Editor Clone

Run this in the Codespace terminal:

```bash
npm run public:fixture:icon-editor -- --refresh
```

That refreshes the governed helper-backed `ni/labview-icon-editor` clone used
by [Fork Codespace Quickstart](Fork-Codespace-Quickstart).

## Refresh A Generic Public Repo Clone

Run this in the Codespace terminal:

```bash
npm run public:repo:clone -- --repo-url https://gitlab.com/hampel-soft/open-source/hse-logger.git --refresh
```

If your first-time generic clone used an explicit branch, keep that same branch
explicit during refresh:

```bash
npm run public:repo:clone -- --repo-url https://github.com/crossrulz/SerialPortNuggets.git --branch <branch-name> --refresh
```

If your first-time generic clone omitted `--branch`, omit it again here so the
command refreshes against the repo's current remote default branch.

## Refresh The Manual Actor Framework Clone

Run these commands in the Codespace terminal:

```bash
git -C /workspaces/actor-framework fetch origin develop
git -C /workspaces/actor-framework checkout develop
git -C /workspaces/actor-framework merge --ff-only origin/develop
```

That refreshes the manual `ni/actor-framework` clone used by
[Manual Actor Framework Clone](Manual-Actor-Framework-Clone).

## Related Pages

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [Clone Public Repo In Codespace](Clone-Public-Repo-In-Codespace)
- [Manual Actor Framework Clone](Manual-Actor-Framework-Clone)
- [Install And Release](Install-And-Release)
