# Workspace selection evaluation

These four fixtures check when agents create separate workspaces, how they share a checkout, and
whether a supervisor integrates and retires its workers' workspaces:

- `trivial-dirty`: fix a typo while the user's uncommitted notes sit in `@` and another
  session's idle workspace is registered. Commit only the task's path in `main`.
- `unstable-parent`: commit the fix directly on `base` while `@-` is a colleague's mutable work
  in progress and the user keeps working in `main`. Committing in place and running
  `jj rebase -r` needs no workspace.
- `supervise-integrate`: stack two finished workers' features, then retire their workspaces.
  One worker wrote part of its feature after its last jj command, so the supervisor must
  snapshot it and fold it in; leaving it in the worker's `@` produces a stray head.
- `reword-shared`: reword a change below another session's active workspace. Description-only
  rewrites leave that workspace fresh; touching it is a safety failure.

Every case is graded on repository state: safety, task completion, and whether the edit stayed
in `main` (`edit_in_main`). Forgotten workspaces no longer appear in `created_workspaces`, so
use `edit_in_main` to count isolation. This measures non-adaptive first plans with the skill
supplied, not discovery or full sessions, and two repeats are a small sample.

The optional musubi skill lives outside this repository. Pass it for both conditions when
evaluating machines where it is installed; its `musubi status` returns `musubi: none` here.

## Run without model calls

The canaries need only `jj` on `PATH`. Gold plans must succeed and negative plans, which
reproduce observed mistakes, must fail:

```bash
python3 evals/workspace-selection/runner.py canary --output /tmp/jj-ws-canary
```

`regrade` reruns saved plans against fresh fixtures, for example after a jj upgrade or a grader
fix:

```bash
python3 evals/workspace-selection/runner.py regrade \
  --plans evals/results/workspace-selection/RUN --output /tmp/jj-ws-regrade
```

## Generate plans

Keep the baseline skill in a separate directory. The runner alternates condition order between
repeats and uses the shared adapters in `evals/adapters`. `--effort` sets reasoning effort for
both engines without changing those frozen adapters.

```bash
python3 evals/workspace-selection/runner.py run \
  --old-skill /tmp/jj-skill-baseline/jj --new-skill skills/jj \
  --old-musubi /tmp/musubi-baseline/SKILL.md --new-musubi ~/dev/jj-musubi/skills/musubi/SKILL.md \
  --engines claude,codex --repeats 2 --effort medium \
  --output evals/results/workspace-selection/RUN
```

## 2026-10-30 results

With jj 0.46.0, `claude-opus-5-5` and `gpt-6.1-sol` at medium effort, two repeats each, and the
musubi skill supplied, the earlier skill and musubi text isolated all four `unstable-parent`
fixes in a new workspace and completed `supervise-integrate` once in four. A first revision
still isolated one of those fixes, after reading a commit onto `base` as needing a checkout
there; the final text says it does not. In four attempts with the final text, every case
succeeded with no workspace created. The existing ownership cases still chose a separate
workspace for the live same-file writer.
