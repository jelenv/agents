# Baseline, triage, recheck and report

## Baseline

Before your first edit, run the repo's tests for the touched area and note the result. Done when you hold it; a red test is evidence for triage, and the recheck compares against it.

## Triage

Every finding is a **second opinion**, your own included: evidence you weigh finding by finding, not a to-do list. A finding is no more proven for being yours.

1. Weigh a `Rethink` finding (yours or a reviewer's) first, unverified or not. If it holds and the user has not yet seen it, stop before editing: send the findings per REVIEW.md and ask — rethink, or fix within the current approach?
2. Settle every other **unverified** finding with a real check (a focused test run, a scratch script, reading the caller it guesses about); it ends proven or disproved.
3. Every finding ends **applied** or **skipped** with a one-line reason: disproved, out of scope (reaches beyond the touched files), a nitpick not worth the churn, wrong for this repo's workflow (e.g. merge-commit handling in a squash-merge repo). Nitpicks are a judgement call: apply the cheap, clearly better ones.

Done when every finding is applied or skipped, or you stopped at step 1.

## Recheck

Rerun the baseline tests, plus lint, format and `git diff --check` for the touched area. Done when nothing is worse than the baseline: a failure your fixes caused gets fixed before the report.

## Report

- What changed, grouped by pass.
- What was skipped, with the reason; out-of-scope Design findings first.
- Checks and experiments actually run, and their result against the baseline.

Done when the report is sent with a question: commit?
