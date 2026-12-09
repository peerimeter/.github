# Repository guidance

This is the independent `peerimeter/.github` repository. It contains the Peerimeter organization profile, project website, assets, and shared planning documents. The sibling `../peerimeter-agent`, `../peerimeter-service`, and `../peerimeter-dashboard` directories are separate Git repositories; the workspace parent is not a repository.

## Where to look

- `README.md`: public project overview and current status.
- `docs/index.html` and `docs/CNAME`: project site and domain.
- `assets/`: site and profile artwork.
- `docs/planning/plan.md`: product scope, architecture, phases, and acceptance criteria.
- `docs/planning/additional-plan.md`: later clarifications and requirements.
- `docs/planning/progress.md`: overall progress and native verification evidence.
- `docs/planning/codex-prompt.md`: historical implementation handoff; check current code and status before using it.

## Workspace setup and maintenance

### Workspace setup

Start AI coding agents from the workspace root, the directory containing
`.github`. Ensure the three code repositories are checked out there as sibling
directories: [`peerimeter-agent`](https://github.com/peerimeter/peerimeter-agent),
[`peerimeter-service`](https://github.com/peerimeter/peerimeter-service), and
[`peerimeter-dashboard`](https://github.com/peerimeter/peerimeter-dashboard).
If any are missing, check them out into the workspace root.

Also make the workspace instructions available as `AGENTS.md` in the workspace
root, pointing to `.github/workspace/AGENTS.md`. Prefer a symlink; if the OS or
permissions do not allow one, copy the file there instead. If a root-level
`AGENTS.md` already exists, inspect it and preserve its instructions while
adding the shared workspace pointer; do not overwrite it. The pointer directs
agents to `.github/AGENTS.md` for the shared workspace guidance.

Make the `.agents` directory available from the workspace root as a symlink to
`.github/.agents`, so Codex can discover the project skills when started from
the workspace root. If symlinks are unavailable, create root `.agents/skills/`
and copy project skills there without overwriting existing paths. If root
`.agents` is already a directory, preserve it, create its `skills/` directory
if needed, and make each project skill available there with a symlink (or a
non-overwriting copy if symlinks are unavailable). Leave same-name paths
untouched and report conflicts. When refreshing copied skills, compare them
with `.github/.agents` and merge updates without overwriting local edits. If
`.github/.claude` exists, also symlink it into the workspace root as `.claude`
so Claude Code can discover its project settings or skills. Preserve any
existing root `.claude` path; inspect it before deciding whether it can be
reused, and do not overwrite it.

## Working agreements

- Keep planning claims aligned with the agent, service and dashboard READMEs, their current implementations, `docs/planning/progress.md`, and actual CI evidence. The shared tracker is in this repository; do not expect duplicate per-repository progress files. Distinguish implemented features, planned features, and unverified network scenarios.
- Preserve the three-code-repository separation (`peerimeter-agent`, `peerimeter-service`, `peerimeter-dashboard`). Make changes and commits in the affected repository only; do not treat sibling changes as one atomic commit. This `.github` repository remains the shared planning/site repository.
- Peerimeter uses direct WireGuard connections without a relay. Do not claim STUN alone guarantees NAT traversal.
- Follow the shared [repository conventions](docs/repository-conventions.md) for secrets, commits, branches, pull requests, checks and completion claims.
- Use the authenticated GitHub CLI (`gh`) for GitHub-hosted operations, including pull requests, issues, reviews, checks, and repository settings. Use local `git` for working-tree and commit operations, and for remote transport with `git fetch` and `git push`. Prefer `gh` over GitHub connectors or browser-based workflows, and check `gh auth status` when the authenticated identity matters.
- When opening a pull request, do not create a temporary file for its description. Pass the multiline body directly to `gh pr create --body` with safe shell quoting.
- In `peerimeter-service`, keep the Go module directive at `go 1.27` and pin the exact development/CI patch release in `.go-version`. Service CI and container builds should use that pinned release.
- In `peerimeter-service`, use `direnv` whenever running commands in the repository so `.envrc` loads the local `.env` (run `make env` if `.env` is missing). Keep `.env` local and untracked; run commands with the shell's direnv integration so those variables are loaded.
- On Termux (workspace paths commonly contain `/data/data/com.termux.nix/`), load the current directory's allowed `.envrc` into the active Bash shell with `eval "$(direnv export bash)"` before running repository commands. Avoid `direnv exec . <command>` there; it exited with status 139 while setting up this Devbox environment. This loads the repository's Devbox environment and, in `peerimeter-service`, its short PostgreSQL socket path and local `.env` automatically. Run `make env` if the service `.env` is missing, and keep `.env` untracked.
- In GitHub Actions workflows, use explicit action release tags and maintain `.github/workflows/actions.lock` with `gh actions-lock`. CI must run `gh actions-lock --verify`; update the generated lock whenever workflow action references change, and never edit the lock by hand.
- Assign every PR, including documentation-only PRs, to the GitHub user who requested the work. Use `@me` with `gh pr edit` only when the authenticated `gh` account is that requester; otherwise specify the requester's GitHub username explicitly.
- Review local changes with `coderabbit review` before opening or updating a PR when the CodeRabbit CLI is installed and available. Stage new files before review, or use `--include-untracked` when the installed CLI supports it, and confirm the selected review includes all intended files. If the CLI review hits a rate limit, use the `gemini-review` skill to review the same local changes when its Antigravity CLI is available. Report when either local review tool is unavailable or the fallback cannot run; continue to inspect GitHub review feedback on every PR head as described below.
- For mandatory phase-end reviews, only a completed CodeRabbit review or an Antigravity CLI (`agy`) review qualifies. Confirm CodeRabbit analyzed the exact final commit; skipped, rate-limited, or status-only output without analysis does not count. For `agy`, the reviewer must not have implemented the changes. Record the review tool, reviewer/model when available, exact reviewed SHA, findings and resolutions, deferred items, and outcome in `docs/planning/progress.md`.
- Keep shared CodeRabbit agent skills in `.github/.agents/skills`. The `coderabbit skills install` CLI command targets detected user-level agent skill directories; use a project-scoped skills installer when adding CodeRabbit skills to this workspace.
- Auto-merge is the default for every PR. After opening a PR, verify repository settings require status checks, all review conversations to be resolved, and **Require branches to be up to date before merging**; then enable auto-merge immediately and let branch protection gate the merge. If any of those protections are absent, leave auto-merge off and report the configuration gap.
- Keep general settings for the Peerimeter repositories aligned: enable auto-merge, **Always suggest updating pull request branches**, delete head branches after merge, allow rebase merges only, and disable merge commits and squash merges. Protect code `main` branches with strict required checks (`check` and `CodeRabbit`), resolved conversations, linear history, and no force-push or branch deletion; approval count may remain zero unless the project owner changes it. The `peerimeter/.github` docs/site repository requires `CodeRabbit` only; do not require a `check` status there unless a workflow that reports it is added.
- Inspect automated review feedback on every current PR head, including CodeRabbit findings. Verify each finding against the current change, fix valid issues, and resolve every review conversation before the PR can merge. Recheck feedback after each push; required checks, conversation resolution, and strict branch freshness must pass before auto-merge completes.
- Track each pull request through its lifecycle until it is merged or explicitly closed. Recheck CI, automated reviews, merge conflicts, and auto-merge status after updates; resolve blockers when possible and report the current state. An open PR is ongoing work, not a completed task.
- Do all project file changes in dedicated worktrees; leave the primary
  checkout's files untouched. The primary checkout may be used to fetch and
  fast-forward `main` before branching and after merge. Before feature work,
  update local `main` from `origin/main` and branch from it. After a PR merges,
  fast-forward local `main` and leave the repository checked out there.
- When creating a task worktree, symlink existing local-only `.env`, `.devbox`,
  and `node_modules` paths from the primary checkout, plus any compatible,
  repository-documented dependency/cache directories. Treat the symlinks as
  read-only: before changing `.env` or installing/updating linked dependencies,
  replace only the worktree symlink with an independent path. Link dependencies
  only when their installed versions match the worktree lockfile. Never
  overwrite an existing worktree path or stage these symlinks; see
  [repository conventions](docs/repository-conventions.md) for the full rule.
- For site or documentation changes, inspect the rendered content and check that links, status claims, and references to the other repository are accurate. Record the actual checks performed.
- Whenever `docs/planning/progress.md` changes, update the project progress UI in `docs/index.html` in the same change. Derive its percentage from the phase checklist using equal phase weights: completed = 1, in progress = 0.5, not started = 0; divide by the total number of phases and round to the nearest whole percent. Keep the formula and phase counts visible or linked from the UI so the estimate can be understood.
