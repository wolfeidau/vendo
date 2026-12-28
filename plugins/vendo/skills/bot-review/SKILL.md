---
name: bot-review
description: Review a GitHub pull request with deep-review in an isolated git worktree and post the review, check fixes and approve, and optionally push fixes, under the GitHub App bot identity via vendo. Use only when the user asks for a bot review, e.g. "bot-review 42" or "bot-review 42 fix".
argument-hint: "<PR#> [fix] [approve]"
disable-model-invocation: true
---

# Bot Review

Review a pull request in an isolated worktree, then act on GitHub as the GitHub App (`<slug>[bot]`) through `vendo exec`. The user's own checkout, index and branches are never touched.

Arguments: $ARGUMENTS

- `<PR#>`: required pull request number in the current repository.
- `fix`: after posting the review, fix the findings in the worktree and push them to the PR branch.
- `approve`: in round 1, when there are no findings, approve without the confirmation dialog. An explicit "approve" from the user counts as this argument.

There are two rounds. Round 1 reviews the whole PR, and any finding holds the merge. Round 2 only checks that those findings are done, then approves. When the user asks to review the fixes, that is round 2.

## Hard rules

- Every GitHub write goes through `vendo exec` with the narrowest preset or `-p` set listed below. One `vendo exec` per action.
- Every `vendo` command passes `--profile "$PROFILE"` from preflight, and every `vendo exec` also passes `-r "$REPO"`. Never rely on vendo's `default_profile` or on the `origin` remote, and never use another owner's profile.
- Never run `vendo token`, `op read`, `gh auth token`, `vendo exec --no-revoke` or `vendo exec --all-repos`, and never print `GH_TOKEN`.
- Never force-push, rewrite the PR branch's history or push to any branch other than the PR head branch.
- Never change files under `.github/workflows/`; the app has no `workflows` permission. Report such fixes as findings instead.
- Show the user what will be posted or pushed and get confirmation before each GitHub write. The one exception is the round 2 approval, which is preauthorized when every condition in section 5 holds.
- Never approve while a finding is open.
- Never sign with the user's key: pass `-c commit.gpgsign=false` to every `git commit`, including in scratch repositories.
- Always remove the worktree at the end, including on failure.
- End every review body, inline comment and PR comment you post with `Reviewed by <model>`, where `<model>` is your own model name and version as your system prompt states it (for example `Reviewed by Claude Opus 5.5`). Do not guess it or copy the example.

## 1. Preflight

```sh
gh pr view "$PR" --json number,url,state,isCrossRepository,headRefName,headRefOid,baseRefName
```

Stop if the PR is not `OPEN`. In `fix` mode, stop if `isCrossRepository` is true: an installation token cannot push to a fork. Offer a review-only run instead.

Record `HEAD_REF`, `HEAD_SHA` and `BASE_REF` from the output.

Resolve the repository and vendo profile from the PR URL, since `origin` may be a fork. Profiles are named after the lowercased owner (org or user) of the repository, and each has its own credentials:

```sh
REPO="$(gh pr view "$PR" --json url --jq '.url | split("/")[3:5] | join("/")')"
PROFILE="$(printf '%s' "${REPO%%/*}" | tr '[:upper:]' '[:lower:]')"
vendo perms --profile "$PROFILE"
```

If vendo reports `profile "..." not found`, stop and tell the user which profile is missing. Do not fall back to another profile.

Pick the round from the bot's latest review:

```sh
slug="${PROFILE}-review"
gh pr view "$PR" --json reviews --jq "[.reviews[] | select(.author.login == \"$slug\")] | last | {state, commit: .commit.oid, body}"
```

- No bot review: round 1 (sections 3 and 4).
- `CHANGES_REQUESTED`, or `COMMENTED` with findings: round 2 (section 5). Record its commit as `REVIEWED_SHA`.
- `COMMENTED` without findings: if the head has moved, ask whether to run round 1 again; otherwise offer to approve with `AskUserQuestion` (`Approve` or `Don't post`), and on `Approve` post the section 4 approval without reviewing again.
- `APPROVED`: if the head has moved, ask whether to run round 1 again; otherwise stop and say it is already approved.

## 2. Worktree

Keep the worktree inside the git directory so it never shows up in the user's working tree:

```sh
common="$(git rev-parse --path-format=absolute --git-common-dir)"
wt="$common/bot-review/pr-$PR"
git worktree remove --force "$wt" 2>/dev/null; git worktree prune
git fetch origin "$BASE_REF" "pull/$PR/head"
git worktree add --detach "$wt" "$HEAD_SHA"
[ -f "$wt/mise.toml" ] && mise trust -q "$wt"
scratch="$(mktemp -d)"
```

Confirm `git -C "$wt" rev-parse HEAD` equals `HEAD_SHA`. If the fetch did not bring in `HEAD_SHA`, the PR moved during preflight; rerun preflight.

Run every later command inside `$wt` (`cd "$wt"` or `git -C "$wt"`). Write temporary files to `$scratch`, never into the worktree.

## 3. Review (round 1)

Invoke the `vendo:deep-review` skill with the scope `origin/$BASE_REF...HEAD in $wt (PR #$PR)`, and run all of its checks inside `$wt`. Running the repository's tests there is fine. If the repo's toolchain is managed by mise, run `mise install` in `$wt` first, then `git -C "$wt" checkout -- mise.lock` if it changed.

`$wt` is a disposable worktree: temporary edits such as mutation or probe tests are allowed there or in a separate scratch worktree, as long as `git -C "$wt" status --porcelain` is empty again before posting.

A finding is something that should change before this PR merges. There is no blocking or non-blocking split.

- Drop nits: style, naming, wording, or anything not worth holding the PR for.
- Post every confirmed defect in what the PR adds or changes as a finding, including edge cases, missing limits, and mismatches with the PR's own spec or docs. Low likelihood, or a fix that also needs a spec change, does not make it a follow-up.
- Existing problems are findings only if the PR makes them worse or claims to fix them. List others in chat as possible follow-ups, not on the PR. Before listing a follow-up, check that the problem exists on the base branch or that the work is outside the PR's scope; otherwise it is a finding. Raise a serious security or data-loss problem with the user straight away.
- Confirm each finding with evidence before posting it. Before suggesting a fix, check that it does not break something else, since round 2 does not review again.

## 4. Post the review (round 1)

Choose the event:

- `REQUEST_CHANGES` if there is any finding.
- `APPROVE` with the body "No findings." if there are none. Post `COMMENT` instead only if the user picks it in the dialog.

Build `$scratch/review.json`:

```json
{
  "commit_id": "<HEAD_SHA>",
  "event": "REQUEST_CHANGES",
  "body": "<one-line verdict, findings that cannot be anchored inline, open questions, verification run>",
  "comments": [
    {"path": "<file>", "line": 123, "side": "RIGHT", "body": "<finding: problem, impact, evidence, suggested direction>"}
  ]
}
```

Post every finding as its own inline comment so that it gets a thread. Check each line against `git -C "$wt" diff origin/$BASE_REF...HEAD -- <file>`: added and context lines can be anchored, and anything else makes GitHub reject the whole review. Only findings that cannot be anchored go in `body`, with their `path:line`. Number the findings across both, most severe first.

Print the event and the full rendered review in chat, then confirm with `AskUserQuestion`. With findings: `Post review` or `Don't post`. With none: `Approve (Recommended)`, `Comment only` or `Don't post`; skip the dialog if `approve` was given. Keep the dialog short, with no preview. If the user rejects the dialog, ask what they want changed; do not switch to another format. Then post it:

```sh
vendo exec --profile "$PROFILE" -r "$REPO" --preset pr-review -- gh api -X POST "repos/$REPO/pulls/$PR/reviews" --input "$scratch/review.json" --jq .html_url
```

If GitHub returns 422 because of an inline anchor, move that comment into `body` and retry once.

If token minting fails with `not accessible to the parent installation`, the repository is not in the app's installation. Stop, keep `$scratch/review.json`, and tell the user to add the repository to the installation and ask for a retry. Do not work around it.

## 5. Check the fixes and approve (round 2)

This is a check, not another review. Do not run `vendo:deep-review` or look for new findings.

1. Collect round 1's findings and any replies:
   ```sh
   gh api --paginate "repos/$REPO/pulls/$PR/comments" --jq '.[] | {id, in_reply_to_id, user: .user.login, path, body}'
   gh pr view "$PR" --json reviews,comments
   ```
2. Read `git -C "$wt" diff "$REVIEWED_SHA" HEAD`, and mark each finding **done**, **declined** (a maintainer gave a reason) or **open**. Confirm done by rerunning the evidence that raised it, not by reading the reply.
3. Run the repository's documented verification in `$wt` and check CI.
4. Approve if every finding is done or declined, verification and CI pass, and the PR head still equals `HEAD_SHA`:
   ```sh
   jq -n --arg s "$HEAD_SHA" --arg b "All review findings are resolved as of ${HEAD_SHA:0:7}.

Reviewed by <model>" '{commit_id: $s, event: "APPROVE", body: $b}' > "$scratch/review.json"
   vendo exec --profile "$PROFILE" -r "$REPO" --preset pr-review -- gh api -X POST "repos/$REPO/pulls/$PR/reviews" --input "$scratch/review.json" --jq '.state, .html_url'
   ```
   If any finding was declined, say so in the body instead of "resolved".
5. Otherwise do not post. Tell the user which findings are open or what failed.

Stop and ask before approving if the new commits include changes unrelated to the findings, or if a fix itself breaks something. Those are the only new problems to raise.

## 6. Fix and push (`fix` mode only)

1. Get the bot identity. Each profile's app is named `<profile>-review`, so no `vendo check` is needed (`slug` comes from preflight):
   ```sh
   bot_id="$(gh api "users/${slug}%5Bbot%5D" --jq .id)"
   ```
   If that lookup returns 404, the app does not follow that naming: take the slug from `vendo check --profile "$PROFILE"` (`App: <slug> (ID: <n>)`) and update this skill.
2. Make the smallest fix for each finding in `$wt`, following the repository's conventions (`AGENTS.md`, `CLAUDE.md`). Skip findings that need a product decision, and list them in the report.
3. Run the repository's documented verification in `$wt`. Do not push if it fails; report the output instead.
4. Check `git -C "$wt" status --porcelain`: only the fix files may be changed. Restore anything else (such as a `mise.lock` touched by `mise install`), then stage the fix files by name. Commit as the bot, using Conventional Commits with a bullet body for non-trivial changes:
   ```sh
   git -C "$wt" -c commit.gpgsign=false -c user.name="${slug}[bot]" \
     -c user.email="${bot_id}+${slug}[bot]@users.noreply.github.com" \
     commit -m "fix: <summary>" -m "<body>"
   ```
5. Show the user `git -C "$wt" log --stat origin/$BASE_REF..HEAD` restricted to the new commits, get confirmation, then push as a fast-forward:
   ```sh
   vendo exec --profile "$PROFILE" -r "$REPO" -p contents=write -p metadata=read -- \
     git -C "$wt" -c credential.helper= -c 'credential.helper=!gh auth git-credential' \
     push "https://github.com/$REPO.git" "HEAD:refs/heads/$HEAD_REF"
   ```
   If the push is rejected as non-fast-forward, someone pushed to the PR meanwhile. Stop and report; do not rebase or force.
6. Optionally, add a short top-level note listing the fix commits:
   ```sh
   vendo exec --profile "$PROFILE" -r "$REPO" --preset pr-comment -- gh pr comment "$PR" -R "$REPO" -F "$scratch/fixes.md"
   ```

## 7. Clean up and report

```sh
git worktree remove --force "$wt"; git worktree prune; rm -rf "$scratch"
```

Report:

- The round, the review URL and event.
- In round 2: each finding as done, declined or open.
- Follow-ups kept off the PR, each with why it is not a finding (already on the base branch, or outside the PR's scope).
- In `fix` mode: the pushed commit SHAs, the findings left unfixed and why, and the verification result.
- If the user has `HEAD_REF` checked out locally, remind them to run `git pull --rebase` before pushing again.
