# Parallel workspaces in jj

Workspaces isolate checked-out files, not history.

Use the [workspace selection guidance](../SKILL.md#workspace-selection-and-parallel-work) to
decide whether isolation is needed. This reference covers sharing a checkout and managing
separate workspaces.

## Choosing a base

When a separate workspace is needed, create it at the revision the task needs:

```bash
jj workspace add --name NAME -r BASE PATH
```

Do not pass `--ignore-working-copy` to `workspace add`: it must populate the new working copy.
In a colocated repository, `workspace add` also creates a Git worktree by default. If that fails
because Git is older than 2.42, retry with `--no-colocate`.

`BASE` can be an unpublished mutable dependency; it need not be `main` or immutable. Specify it
explicitly: without `-r`, the new workspace starts from the closest immutable ancestor,
`heads(::@ & immutable())`, unless `revsets.workspace-add` overrides it, so it omits
unpublished work below `@`.
Rewriting a mutable base also rebases descendants and can make your workspace stale. Run
`jj workspace update-stale` in your own workspace when jj reports this, then use `jj status` and
`jj log` to inspect conflicts and divergent changes as described under [recovery](#recovery).

## Supervising parallel work

After workers finish, run `jj -R PATH status` in each task-owned workspace so late edits are
included in the review. Review the resulting changes and record their change IDs. Choose commit
boundaries using [Commit and describe](../SKILL.md#commit-and-describe).

Use the existing [rebase guidance](../SKILL.md#rebasing-moving-changes) to integrate the selected
changes into the intended history. Select the changes by ID: a worker's `@` may be empty or
contain distinct work, so `@-` is not necessarily its result. Verify the combined result before
[retiring the workspaces](#ownership-and-cleanup).

## Ownership and cleanup

Record the names and paths of workspaces this task creates, including through workers, and who
is responsible for retiring them. A sibling appearing in `jj workspace list` may belong to an
unrelated session; its presence is not permission to clean it up. Retire a workspace only when
cleanup is your responsibility and every command or agent using it has finished. If you handed
it to another session or find unexpected edits, leave it in place and report it. A clean diff
does not account for ignored files or processes using the directory.

Snapshot pending tracked edits in the owned workspace before cleanup so they remain in history.
From another checkout, run `jj --ignore-working-copy workspace forget NAME`; it unregisters the
workspace and leaves its directory in place without snapshotting that other checkout. In a
colocated repository, it also removes the matching Git worktree. Do not use
`jj workspace remove` or Git worktree commands for cleanup; `workspace remove` permanently
deletes the directory, including ignored files. Move the whole directory, including ignored files
and `.jj`, to recoverable system trash. Use an absolute path and check the operation's exit
status:

- macOS, with native `trash`: `trash --stopOnError "$workspace_path"`.
  Native macOS `trash` does not accept `--`; an absolute path also avoids option-like names.
- Linux: `gio trash -- "$workspace_path"` or installed `trash-put "$workspace_path"`.
- Windows: use Explorer's Recycle Bin operation or a verified tool with recycle semantics.
  An unguarded `SendToRecycleBin` API can permanently delete in a noninteractive session;
  [Microsoft documents the interactive-context restriction][windows-recycle].

If a trash tool is unavailable, the volume does not support trash, or the operation fails, leave
the directory in place and report it. Never fall back to `rm`, `rmdir`, `Remove-Item`, or
`shutil.rmtree`, and do not empty the trash as part of workspace cleanup.

[windows-recycle]:
  https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio.filesystem.deletedirectory

## Sharing a checkout

For closely collaborating agents, agree on file ownership or take turns editing the same files.
Let one coordinator handle commits and history edits; workers edit assigned files and report back.
Run builds and tests after the relevant writers finish or pause so checks see a stable combined
tree. A shared checkout's test result covers that combined tree, not an individual worker's patch.

- Scope commits, squashes, and restores as described under
  [Commit and describe](../SKILL.md#commit-and-describe).
- While unrelated edits are pending, do not describe `@`, move it to another revision, or
  rewrite its ancestors in ways that change those edits. To move only your committed change,
  `jj rebase -r CHANGE -d BASE` leaves unrelated pending files on disk, though your own edits
  leave the checkout.
- Run `jj diff -s` at the start and before each commit. If unexpected edits appear or change,
  pause and coordinate with their writer before committing.

A fileset or interactive hunk selection cannot prevent a later write to the same file from being
included when your command snapshots it. If overlapping edits cannot be coordinated, use a
separate workspace. Do not copy the entire shared pending diff into your workspace; it may
contain unrelated edits.

## Before rewriting shared history

Find registered working copies below any root the operation may rewrite:

```bash
jj --ignore-working-copy log -r 'ROOTS:: & working_copies()'
```

`ROOTS` must include all rewrite roots. For example, use `(S | D)` for
`squash --from S --into D`; experiments showed that descendants on both sides can be rewritten.

This checks affected ancestry, not visibility: visible commits are repository-wide. It is also
only a point-in-time check; it cannot prevent another process from targeting the same change,
sharing the same workspace, or acting afterward.

A description-only rewrite needs no check. jj compares trees, not commit IDs, so sibling
checkouts stay fresh, even with unsnapshotted edits; it can still diverge if another process
rewrites the same change concurrently. Tree or parent changes can make sibling working copies
stale, displace unsnapshotted edits into divergent commits, or create rebase conflicts.

If a tree-changing rewrite would affect an unrelated session's workspace, keep the fix in its own
child change instead of squashing it into shared history. Do not snapshot or run
`workspace update-stale` in an unrelated session's workspace. Repeat the check before squashing.

## Recovery

After `workspace update-stale`, check for conflicts and divergent changes. The command preserves
unsnapshotted contents, but may put them in a divergent commit while checking out another
successor. Inspect the commits before folding displaced edits into the intended change.
