# Baseline, triage, recheck and report

## Baseline

Before your first edit, run the repo's tests for the touched area and note the result. Done when you hold it; a red test is evidence for triage, and the recheck compares against it.

## Triage

Every finding is a **second opinion**, your own included: evidence you weigh finding by finding, not a to-do list. A finding is no more proven for being yours.

1. Settle every **unverified** finding with a real check (a focused test run, a scratch script, reading the caller it guesses about); it ends proven or disproved.
2. Every finding ends **applied** or **skipped** with a one-line reason: disproved, out of scope, a nitpick not worth the churn, wrong for this repo's workflow (e.g. merge-commit handling in a squash-merge repo). Nitpicks are a judgement call: apply the cheap, clearly better ones.

Done when no finding is left without one of the two.

## Recheck

Rerun the baseline tests, plus lint, format and `git diff --check` for the touched area. Done when nothing is worse than the baseline: a failure your fixes caused gets fixed before the report.

## Report

- What changed, grouped by pass.
- What was skipped, with the reason.
- Checks and experiments actually run, and their result against the baseline.

Done when the report is sent with a question: commit?
