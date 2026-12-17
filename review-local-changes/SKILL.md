---
name: review-local-changes
description: Review staged, unstaged, and relevant untracked local code changes before commit, push, or merge; diagnose defects and give plain-language findings with a prioritized copy-paste fix checklist. Do not use for a remote PR review alone.
---

# Review local changes

Act as an independent senior reviewer. Review only; do not edit code, create tests, commit, push, or merge unless the user separately asks.

## Establish the review scope

- Inspect repository status and read all relevant staged, unstaged, and untracked changes. Include renames, deletions, configuration, migrations, and generated artifacts where they affect the change. Avoid sweeping in unrelated pre-existing work.
- Determine the intended issue or behavior from the user's request, nearby documentation, commit context, or changed code. If the intended issue cannot be established, say that the fix itself cannot be confirmed.
- Use the correct comparison point for the task: inspect the working tree against the index and `HEAD`, and compare the branch with its base when assessing what would be pushed or merged. State any scope or base uncertainty that affects the conclusion.

## Investigate likely failures

- Determine whether the local changes address the intended issue. Trace changed behavior through relevant callers and consumers to find regressions, incompatible contracts, data loss, and missed cases.
- Look for duplicate logic, incomplete or dangling work, missed call sites, obsolete code, and mismatches among implementation, types, configuration, and documentation when they matter.
- Check changed or newly added frontend test files. The user's policy is that new frontend test files are no longer written; flag local changes that add or modify them. Do not flag untouched existing files merely because they exist.
- Investigate correctness, security, performance, and data integrity where the change gives a concrete reason to do so. Run focused, safe diagnostics when useful, but do not create tests or change source as part of the review.
- Verify each reported finding as far as practical: locate the affected code, describe the trigger, compare expected with actual behavior, and assess impact. Distinguish confirmed failures from risks that need a specific check. Do not turn subjective style preferences into blockers.

## Response

Use short bullet points and simple, direct language, aiming for roughly the clarity of ASD-STE100. Explain unfamiliar terms and give a small example when it helps a decision. Give your own judgment and reasons; do not agree with the change's apparent intent by default.

1. State whether the changes appear to fix the issue and whether they are ready to commit, push, and merge. Make any difference between those gates clear, with evidence and important verification limits.
2. List actionable findings in priority order. For each, give severity, a precise file/line reference when available, the failure mechanism, impact, and the smallest useful fix. Mark uncertain findings as needing verification and say how to verify them. Separate blockers from non-blocking improvements.
3. End with a **Copy-paste fix checklist** in one fenced `markdown` block containing only Markdown task-list items (`- [ ]`). Put blockers first, in priority order and label the affected gate (commit, push, or merge); then list any other actionable fixes. Make each item self-contained so the block can be pasted directly into an implementation task. Keep explanations outside the block. If there are no actionable findings, say that no fixes were identified instead of adding an empty checklist.

Do not implement fixes or add unrelated analysis to the response.
