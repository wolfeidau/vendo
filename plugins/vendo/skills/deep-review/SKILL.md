---
name: deep-review
description: Perform a deep, read-only review of code changes authored by another agent or developer, checking them against the intended behavior and validating each finding with evidence. Use when asked for a deep review of a branch, pull request, patch, commit range, or working-tree changes, such as "deep review" or "deep-review".
argument-hint: "[branch | PR# | commit-range | path]"
model: opus
---

# Deep Review

Review changes against the user's intent and the surrounding repository. Do not write code, edit files, or implement fixes.

Review scope: $ARGUMENTS

If no scope is given, review the current branch against its base branch (`git merge-base HEAD main`), plus any uncommitted working-tree changes.

## Review workflow

1. Establish the intended behavior from the user's request, linked specification, issue, repository instructions, and relevant history.
2. Identify the exact review scope. Inspect the diff, changed files, related tests, and enough surrounding code to understand behavior and established patterns.
3. Check the changes for:
   - Correctness bugs and regressions
   - Missing or incomplete requirements
   - Boundary conditions, error handling, security, and compatibility risks
   - Inadequate, brittle, or missing tests
   - Dead code, untidiness, and stale artifacts
   - Unnecessary complexity or missed refactoring opportunities
   - Problems or ambiguities in the original specification exposed by the implementation
4. Validate suspected issues with repository evidence or focused, non-mutating checks. Do not present unsupported speculation as a finding. Make temporary edits (such as mutation tests or probe tests) only when the caller provides a disposable worktree, and revert them before reporting.
5. For material architecture claims that depend on external standards or established patterns, consult primary authoritative sources and link them. Distinguish documented facts, repository evidence, and project-specific judgment.

## Output

Lead with findings ordered by severity. For each finding:

- State the concrete problem and its user or system impact.
- Cite the relevant file and line as `path:line`.
- Explain the failure scenario or evidence.
- Recommend the smallest practical corrective direction without writing the code.

After the findings, list unresolved questions or assumptions, then give a brief test-coverage assessment. Add a short change summary only when it helps orient the reader.

If no actionable findings exist, say so directly and note any residual risks or validation gaps. Avoid praise, style-only comments, and summaries that obscure substantive findings.
