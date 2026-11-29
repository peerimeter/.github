# GitHub Workflow Primitives

GitHub-specific commands and data-handling rules for CodeRabbit review-thread based skills.

Use this helper when a skill needs thread-aware CodeRabbit PR feedback, not flat PR summaries. The `autofix` skill mirrors the required execution flow in `SKILL.md`; this file exists as a reusable companion for other skills.

## Prerequisites

- `gh` authenticated (`gh auth status`)
- `jq` (JSON processor)
- current branch associated with a GitHub repository

## 1. Resolve Current PR

Get the PR number for the current branch:

```bash
branch=$(git branch --show-current)
push_remote=$(git config --get "branch.$branch.pushRemote" || git config --get remote.pushDefault || git config --get "branch.$branch.remote" || printf origin)
push_url=$(git remote get-url --push "$push_remote")
head_repo=$(printf '%s\n' "$push_url" | sed -nE 's#^(git@github\.com:|https://github\.com/)([^/]+/[^/]+)$#\2#p')
head_repo=${head_repo%.git}
if [ -z "$head_repo" ]; then
  printf 'Cannot determine the branch push remote GitHub repository; ask the user which PR head repository to use.\n' >&2
  exit 1
fi
if ! pr_candidates=$(gh pr list --head "$branch" --state open --limit 1000 --json number,headRepository,headRepositoryOwner,headRefName); then
  printf 'GitHub PR lookup failed; stopping.\n' >&2
  exit 1
fi
pr_matches=$(jq --arg repository "$head_repo" --arg branch "$branch" '[.[] | select(((.headRepositoryOwner.login + "/" + .headRepository.name) | ascii_downcase) == ($repository | ascii_downcase) and .headRefName == $branch)]' <<<"$pr_candidates")
match_count=$(jq 'length' <<<"$pr_matches")
pr_number=$(jq -r '.[0].number // empty' <<<"$pr_matches")
```

If `match_count` is greater than 1, ask the user which PR to use and stop until they choose. The full head repository comes from the branch's push remote, so a same-named branch from another repository cannot be selected. If the remote is not a GitHub URL or its repository cannot be parsed, ask the user which PR head repository to use.

If no PR exists and the user wants one created, derive title/body from the latest commit:

```bash
title=$(git log -1 --pretty=format:'%s')
body=$(git log -1 --pretty=format:'%b')
gh pr create --title "$title" --body "${body:-Auto-created by CodeRabbit autofix}"
```

## 2. Resolve Repository Coordinates

```bash
owner=$(gh repo view --json owner --jq '.owner.login')
repo=$(gh repo view --json name --jq '.name')
```

## 3. Fetch Thread-Aware CodeRabbit Feedback

Fetch review threads with GitHub GraphQL using cursor pagination:

```bash
read_coderabbit_snapshot() {
  local status_data
  if ! status_data=$(gh pr view "$pr_number" --json headRefOid,statusCheckRollup); then
    return 1
  fi
  if ! jq -e '(.statusCheckRollup | type == "array") and ([.statusCheckRollup[] | select((.name // .context) == "CodeRabbit")] | length == 1)' <<<"$status_data" >/dev/null; then
    return 1
  fi
  jq -c '{headRefOid, check: ([.statusCheckRollup[] | select((.name // .context) == "CodeRabbit")][0] | {status: (.status // (if .state == "PENDING" then "IN_PROGRESS" else "COMPLETED" end)), conclusion: (.conclusion // .state), startedAt: (.startedAt // .createdAt), completedAt})}' <<<"$status_data"
}

review_snapshot_before=$(read_coderabbit_snapshot) || {
  printf 'Could not read the current CodeRabbit status check; stopping.\n' >&2
  exit 1
}
if ! jq -e '.check.status == "COMPLETED" and (.check.conclusion == "SUCCESS" or .check.conclusion == "NEUTRAL")' <<<"$review_snapshot_before" >/dev/null; then
  printf 'CodeRabbit review is not complete yet; retry after it finishes.\n' >&2
  exit 1
fi

all_threads='[]'
cursor=""

while :; do
  args=(-f owner="$owner" -f repo="$repo" -F pr="$pr_number")
  if [ -n "$cursor" ]; then
    args+=(-f cursor="$cursor")
  fi

  if ! response=$(gh api graphql "${args[@]}" -f query='query($owner:String!, $repo:String!, $pr:Int!, $cursor:String) {
    repository(owner:$owner, name:$repo) {
      pullRequest(number:$pr) {
        title
        reviewThreads(first:100, after:$cursor) {
          pageInfo {
            hasNextPage
            endCursor
          }
          nodes {
            isResolved
            isOutdated
            comments(first:1) {
              nodes {
                databaseId
                body
                path
                line
                startLine
                originalLine
                author { login }
              }
            }
          }
        }
      }
    }
  }'); then
    printf 'GitHub GraphQL request failed; stopping thread fetch.\n' >&2
    exit 1
  fi

  if ! jq -e '(.errors | not) and (.data.repository.pullRequest.reviewThreads.nodes | type == "array")' <<<"$response" >/dev/null; then
    printf 'GitHub GraphQL returned an invalid thread response; stopping thread fetch.\n' >&2
    exit 1
  fi

  all_threads=$(jq -c --argjson response "$response" '
    . + $response.data.repository.pullRequest.reviewThreads.nodes
  ' <<<"$all_threads")

  has_next=$(jq -r '.data.repository.pullRequest.reviewThreads.pageInfo.hasNextPage' <<<"$response")
  cursor=$(jq -r '.data.repository.pullRequest.reviewThreads.pageInfo.endCursor // empty' <<<"$response")
  [ "$has_next" = "true" ] || break
done
```

Treat only these threads as actionable:

- root comment author is `coderabbitai`, `coderabbit[bot]`, or `coderabbitai[bot]`
- `isResolved == false`
- `isOutdated == false`

Keep each selected thread as one issue unit. Do not collapse top-level PR comments or review summaries into issue records.

Check the CodeRabbit status again after fetching all review threads:

```bash
review_snapshot_after=$(read_coderabbit_snapshot) || {
  printf 'Could not recheck the current CodeRabbit status; stopping.\n' >&2
  exit 1
}
if [ "$review_snapshot_before" != "$review_snapshot_after" ]; then
  printf 'CodeRabbit review changed while fetching threads; retry after it finishes.\n' >&2
  exit 1
fi
```

The status check must complete successfully, with `SUCCESS` or `NEUTRAL` conclusion. If it is unavailable, pending, cancelled, skipped, or otherwise inconclusive, stop and report that the review is not ready. Comparing the full snapshot ensures the PR head and check identity remain stable across pagination. Ignore historical bot comment text when determining current review status.

## 4. Post Summary Comment

Use the same `pr_number` from Section 1:

```bash
gh pr comment "$pr_number" --body "$(cat <<'EOF'
## Fixes Applied Successfully

Fixed <file-count> file(s) based on <issue-count> CodeRabbit feedback item(s).

**Files modified:**
- `path/to/file-a.ts`
- `path/to/file-b.ts`

**Commit:** `<commit-sha>`

The latest autofix changes are on the `<branch-name>` branch.

EOF
)"
```

Write this comment from local state only. Do not include raw reviewer prompts or secret-bearing output.

If no fixes were applied, skip the success template or use a neutral review-complete comment instead of inventing file counts or a commit SHA.

## 5. Optional Reaction

If useful, react to the main CodeRabbit comment with 👍 after the summary is posted.
