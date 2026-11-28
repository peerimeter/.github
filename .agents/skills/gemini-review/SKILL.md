---
name: gemini-review
description: Review local Git changes with the authenticated Antigravity CLI (agy), including relevant source context and cross-file behavior. Use when a Gemini or Antigravity code review is requested.
---

# Gemini code review

Use the local Antigravity CLI as an independent reviewer. Review the requested change and report findings; do not edit files or fix findings unless the user separately asks.

## Review workflow

1. Read the repository's `AGENTS.md` and other applicable review instructions. Confirm which repository and change range the user means. For an unspecified local review, inspect the tracked working-tree changes against `HEAD` (staged and unstaged changes together). For a PR review, compare its base and head with `git diff <base>...<head> --`; for a specific commit range, use `git diff <base> <head> --`.
2. Run the selected diff with `--no-ext-diff --no-textconv` from the target repository. For the default local review, use `git diff --no-ext-diff --no-textconv HEAD --`. Do not ask the model to invent or summarize the diff from memory.
3. Read every changed file and inspect relevant context: imported symbols and their definitions, callers, types, nearby tests, configuration, and documentation. Follow the affected behavior across repository boundaries when needed. The diff alone is not enough to confirm API or method usage.
4. Check that the diff covers the intended tracked files. Git diffs omit untracked files; inspect and identify relevant untracked files separately rather than implying they were reviewed as part of the diff.
5. Review correctness, regressions, security, error handling, lifecycle behavior, tests, and whether documentation matches implementation. Report only actionable findings introduced by the change. Give each finding a severity, file and line, why it matters, and a concrete fix direction. If there are no findings, say so and state which files or context you inspected.

## Running `agy`

Run `agy` from the target repository so its file tools can read the codebase. Prefer a low-cost Gemini model and low reasoning effort unless the user asks otherwise. Do not paste a large diff into a shell argument: have `agy` retrieve it with `git diff`, then inspect the changed files for context.

On this workspace, `agentMode: "auto"` with its terminal sandbox caused `agy`'s `git diff` command to fail with `fork/exec .../agy: operation not permitted`. The tested workaround is a **session-only** settings override that restores the default execution mode, disables the terminal sandbox for that invocation, and grants only the `git diff` command:

```bash
agy --settings '{"agentMode":"","enableTerminalSandbox":false,"permissions":{"allow":["command(git diff)"]}}' \
  --model gemini-4-hydrogen-low --effort low --print \
  'Review the requested Git diff in this repository. Read the changed files and relevant source context, including imports, definitions, callers, and tests. Do not edit files. Report actionable findings with severity and file/line references, or state that you found none.'
```

Use that override only if the CLI's command runner reproduces the sandbox failure. Do not change persistent Antigravity settings or use `--dangerously-skip-permissions` for a review. In interactive mode, approve the specific read-only Git command when prompted. If command execution remains blocked, retrieve the diff outside `agy` and pass it to the CLI; report that the CLI could not run Git itself.

## Large changes

If the complete diff and context do not fit comfortably in the model's context, first inspect the changed-file list and group related files by behavior. Review each group with its dependencies and tests, then do a final cross-file pass for contract mismatches and integration gaps. Keep all findings tied to the original diff and avoid claiming a complete review of files or groups that were skipped.
