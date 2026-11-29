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
5. Delete only local branches already merged into `origin/main`, excluding
   `main` and the branch being resumed. Preserve every branch with unmerged
   commits. Rebase and squash merges may not appear in `git branch --merged`:
   for those candidates, inspect `git cherry -v origin/main <branch>` and the
   associated PR with `gh pr list/view`. Treat `git cherry` only as a candidate
   filter: its patch comparison ignores whitespace. For every non-merge commit
   in the branch, verify its whitespace-sensitive patch ID matches a commit in
   `origin/main`, for example with
   `git show --format= --no-ext-diff <commit> | git patch-id --verbatim`.
   If the matching main commit cannot be identified or the verbatim IDs differ,
   preserve the branch. A branch is safe to remove only when its PR is confirmed
   merged into `main`, every commit has an exact verbatim patch match, it has no
   merge commits in `origin/main..<branch>` (the output of
   `git rev-list --merges origin/main..<branch>` is empty), and no worktree has
   it checked out. `git cherry` does not examine merge commits or their conflict
   resolutions.
   Use `git branch -D` only after those checks,
   because ordinary `git branch -d` cannot recognize rebase-equivalent commits.
   Preserve branches with any unique patch or ambiguous PR/history.
6. Inspect linked worktrees only in repositories that passed step 2. Exclude
   every workspace checkout and every worktree used by the current update,
   including one whose branch is merged. Remove a different worktree only when
   there is evidence it is unused, its checked-out branch is merged into
   `origin/main`, and it has no changes to tracked or untracked files. Check
   ignored files explicitly before removal; preserve them unless their contents
   are confirmed disposable. Remove approved targets only with
   `git worktree remove <path>`. Do not run `git worktree prune` or delete
   worktree directories manually. Preserve missing worktree entries, worktrees
   with uncommitted changes or unmerged commits, detached HEAD, and any
   ambiguous or potentially active worktree; report why each was kept.
7. Report each repository's result, including skipped repositories, preserved
   commits, and branches that could not be updated safely.

Use the tools and Git client available on the current operating system. Do not
assume a shell, terminal, or command syntax specific to one OS.
