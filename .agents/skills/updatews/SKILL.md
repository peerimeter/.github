---
name: updatews
description: Update the Peerimeter workspace repositories to their latest main branches and clean up merged local branches.
---

Update all four repositories in the workspace: `.github`, `peerimeter-agent`,
`peerimeter-service`, and `peerimeter-dashboard`.

1. Locate the workspace root containing `.github`, `peerimeter-agent`,
   `peerimeter-service`, and `peerimeter-dashboard`.
2. Record the current branch and inspect the working tree in each repository.
   Leave repositories with uncommitted changes untouched and report them.
3. In each clean repository, fetch from `origin` and prune deleted remote
   references. Fast-forward local `main` when possible. If `main` has commits
   missing from `origin/main`, preserve them on a new branch before updating
   `main`, and report that branch.
4. Return to the branch recorded before the update, unless it was `main`.
5. Delete only local branches confirmed merged into `origin/main`, excluding
   `main` and the branch being resumed. A direct ancestor of `origin/main` is
   merged. Rebase and squash merges may not appear in `git branch --merged`; for
   those candidates, inspect the associated PR with `gh pr list/view`. A branch
   is confirmed merged when its PR is merged into `main` and the local branch
   HEAD exactly matches that PR's `headRefOid`; this GitHub merge record is
   authoritative for squash and rebase merges. If the branch HEAD differs from
   the merged PR head, preserve it unless every additional commit is separately
   shown to be in `origin/main`. Do not delete branches with unmerged commits,
   ambiguous PR/history, or a worktree still checked out. Use `git branch -D`
   only after confirming the merge, since ordinary `git branch -d` may not
   recognize rebase-equivalent commits.
6. Inspect linked worktrees only in repositories that passed step 2. Exclude
   every workspace checkout and every worktree used by the current update.
   Remove a different worktree only when there is evidence it is unused, its
   checked-out branch is confirmed merged into `origin/main`, and it has no
   changes to tracked or non-ignored untracked files. Ignored files do not block
   removal: after confirming the merge and inspecting the ignored paths, they
   may be deleted along with that worktree. Use
   `git worktree remove --force <path>` only for that confirmed merged worktree;
   this also deletes its ignored and untracked contents. Do not run
   `git worktree prune` or delete worktree directories manually. Preserve
   missing worktree entries, worktrees with uncommitted tracked or non-ignored
   untracked changes, unmerged commits, detached HEAD, and any ambiguous or
   potentially active worktree; report why each was kept.
7. Report each repository's result, including skipped repositories, preserved
   commits, and branches that could not be updated safely.

Use the tools and Git client available on the current operating system. Do not
assume a shell, terminal, or command syntax specific to one OS.
