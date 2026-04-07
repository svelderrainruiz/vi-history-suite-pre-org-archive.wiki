# Manual Actor Framework Clone

Use this when you want to evaluate VI History from your own fork-owned
Codespace against `ni/actor-framework` without relying on a repo-provided clone
helper.

## Preconditions

- you have a fork of `svelderrainruiz/vi-history-suite`
- you have an active Codespace on your fork's `main` branch
- the repo post-create work has already finished

## Goal

End with a clean manual clone of `ni/actor-framework` inside the Codespace so
you can open the repo in the extension development host and inspect VI history
there.

## Procedure

1. Open the terminal in your `vi-history-suite` Codespace.
2. Create a workspace area for public fixture clones:

```bash
mkdir -p .cache/public-fixtures
```

3. Clone `ni/actor-framework` manually:

```bash
git clone https://github.com/ni/actor-framework.git .cache/public-fixtures/actor-framework
```

If the clone already exists and you want the latest upstream `main`, use:

```bash
git -C .cache/public-fixtures/actor-framework fetch --depth 1 origin main
git -C .cache/public-fixtures/actor-framework checkout main
git -C .cache/public-fixtures/actor-framework merge --ff-only FETCH_HEAD
```

4. From the `vi-history-suite` repo window, press `F5` to launch the extension
   development host.
5. In the extension development host window, open this folder:

```text
.cache/public-fixtures/actor-framework
```

6. Trust the workspace if VS Code prompts for trust.
7. Open a tracked LabVIEW VI that has at least two modifying commits.
8. Run `VI History` on that VI.
9. Select one commit checkbox, then a second distinct commit checkbox to
   generate the comparison report automatically.

## Notes

- this path is manual on purpose, so future fork owners can reproduce it
  without waiting for a dedicated helper command
- the extension's core two-commit compare flow is repo-agnostic, while deeper
  benchmark and maintainer-review evidence remain governed separately
- first use may still pull the governed Docker image if it is missing in the
  Codespace session

## Related Pages

- [Fork Codespace Quickstart](Fork-Codespace-Quickstart)
- [User Workflow](User-Workflow)
- [Install And Release](Install-And-Release)
