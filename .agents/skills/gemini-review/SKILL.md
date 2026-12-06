---
name: gemini-review
description: Review local Git changes with the authenticated Antigravity CLI (agy), including relevant source context and cross-file behavior. Use when a Gemini or Antigravity code review is requested.
---

# Gemini code review

Use the local Antigravity CLI as an independent reviewer. Review the requested change and report findings; do not edit files or fix findings unless the user separately asks.

## Review workflow

1. Read the repository's `AGENTS.md` and other applicable review instructions. Confirm which repository and change range the user means. For an unspecified local review, inspect the tracked working-tree changes against `HEAD` (staged and unstaged changes together). For a PR review, identify its base and head and compare them with `git diff <base>...<head> --`; for a specific commit range, use `git diff <base> <head> --`.
2. Run the selected diff with `--no-ext-diff --no-textconv` from the target repository. For the default local review, use `git diff --no-ext-diff --no-textconv HEAD --`. Do not ask the model to invent or summarize the diff from memory.
3. Read every changed file and inspect relevant context: imported symbols and their definitions, callers, types, nearby tests, configuration, and documentation. For a PR or commit-range review, read changed files and context from the head revision, for example with `git show <head>:<path>`; do not rely on a checkout at another revision. For a local working-tree review, inspect the working-tree files. Follow the affected behavior across repository boundaries when needed. The diff alone is not enough to confirm API or method usage.
4. Check that the diff covers the intended tracked files. Git diffs omit untracked files; inspect and identify relevant untracked files separately rather than implying they were reviewed as part of the diff.
5. Review correctness, regressions, security, error handling, lifecycle behavior, tests, and whether documentation matches implementation. Report only actionable findings introduced by the change. Give each finding a severity, file and line, why it matters, and a concrete fix direction. If there are no findings, say so and state which files or context you inspected.

## Running `agy`

Before sending a review request, check the CLI startup banner for a signed-in
account. In interactive mode, inspect the banner shown by that invocation. If
the review will run headlessly, perform the PTY login preflight described in
the Headless fallback section first. If the banner reports an authentication
error or shows no signed-in identity, stop and ask the user to sign in. Do not
assume a prior login is still active.

Run `agy` from the target repository so its file tools can read the codebase. Prefer a low-cost Gemini model and low reasoning effort unless the user asks otherwise. Do not paste a large diff into a shell argument: have `agy` retrieve it with `git diff`, then inspect the changed files for context. Include the exact selected diff command and base/head refs in the initial prompt because a new `agy` session cannot infer them from the caller's context.

On startup, `agy` may ask whether to trust the current folder even when the user
is already signed in. If the target repository is inside the user's configured
workspace and the user authorized the review, you may approve **Yes, I trust
this folder** without asking again. This grants access to that workspace folder
only; it does not authorize edits or broaden command approvals. Continue to
approve only the specific read-only review commands requested for the task. If
the target folder is outside the configured workspace, ask the user before
trusting it.

Use `--prompt-interactive` only when the process has a controlling terminal. In Codex, request an allocated PTY (`tty: true`) and start from the authorized workspace directory. In headless environments it can fail with `bubbletea: error opening TTY: ... open /dev/tty: no such device or address`; do not retry that mode.

On this workspace, `agentMode: "auto"` with its terminal sandbox caused `agy`'s `git diff` command to fail with `fork/exec .../agy: operation not permitted`. The tested workaround is a **session-only** settings override that restores the default execution mode and disables the terminal sandbox for that invocation. Keep `toolPermission` at `request-review` and approve only the requested read-only `git diff` command interactively. Do not add `command(git diff)` to `permissions.allow`: command-prefix grants can also approve redirects that write files.

```bash
agy --settings '{"agentMode":"","enableTerminalSandbox":false,"toolPermission":"request-review"}' \
  --model gemini-4-hydrogen-low --effort low --prompt-interactive \
  'Review the tracked local changes in this repository using exactly `git diff --no-ext-diff --no-textconv HEAD --`. Read the changed files and relevant source context, including imports, definitions, callers, and tests. Do not edit files. Report actionable findings with severity and file/line references, or state that you found none.'
```

Use that override only if the CLI's command runner reproduces the sandbox failure. For a PR or commit-range review, replace the example command and prompt scope with the selected base/head expression. Do not change persistent Antigravity settings or use `--dangerously-skip-permissions` for a review. Approve only the requested read-only Git command when prompted. If command execution remains blocked, retrieve the diff outside `agy` and pass it to the CLI; report that the CLI could not run Git itself.

### Headless fallback

If the review itself must run headlessly, first verify authentication in a
separate PTY preflight because streamed output does not expose the startup
banner. From the target repository, launch `agy --prompt-interactive` with a
minimal prompt that asks it not to inspect files or use tools, and allocate a
PTY (`tty: true`). Read the startup banner before sending any review request.
If the target folder trust prompt appears, approve it only for an authorized
workspace folder. Once the banner shows the signed-in identity, interrupt the
preflight and continue with the headless review. If a PTY is unavailable, the
banner omits the identity, or authentication fails, report that clearly and do
not run the review.

After the preflight, pipe the selected diff into `agy` as a streamed user
prompt. This avoids creating a temporary file or passing a large diff as a
shell argument. Use `jq` to JSON-encode the prompt safely, and ask `agy` to
inspect changed files and relevant context with file tools only; do not ask it
to run terminal commands. Keep the same model, effort, and session-only
settings, and report that `agy` did not run Git itself. Do not relax tool
permissions to bypass the missing TTY. If file access or review still requires
an unavailable terminal prompt, report that the fallback could not run.

Example for tracked local changes, run from the target repository (requires `jq`):

```bash
git diff --no-ext-diff --no-textconv HEAD -- |
  jq -Rsc --arg prompt 'Review the tracked local changes using exactly `git diff --no-ext-diff --no-textconv HEAD --`. Inspect changed files and relevant source context with file tools only. Do not use terminal tools or edit files. Report actionable findings with severity and file/line references, or state that you found none. The selected diff follows:' \
    '{event:"user",message:{content:($prompt + "\n\n" + .)}}' |
  agy --settings '{"agentMode":"","enableTerminalSandbox":false,"toolPermission":"request-review"}' \
    --model gemini-4-hydrogen-low --effort low \
    --input-format stream-json --output-format stream-json |
  jq -r 'select(.event == "result") | .result.response'
```

## Large changes

If the complete diff and context do not fit comfortably in the model's context, first inspect the changed-file list and group related files by behavior. Review each group with its dependencies and tests, then do a final cross-file pass for contract mismatches and integration gaps. Keep all findings tied to the original diff and avoid claiming a complete review of files or groups that were skipped.
