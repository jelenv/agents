---
name: review-changes
description: Review of uncommitted changes, a branch or a PR — ranked findings, you pick what to apply; `autofix` applies what holds up.
disable-model-invocation: true
---

# Review Changes

By default a **read-only** review: you report findings and the user picks what to apply. With **autofix** you triage your own findings and apply what holds up.

Scope, review passes and findings format: [`REVIEW.md`](REVIEW.md) — read it first.

## Steps

1. **Scope** — per REVIEW.md.
2. **Passes** — every pass, per REVIEW.md.
3. **Report** — the findings, then the checks you actually ran. Done when the report ends with a question: which findings to apply?
   - **Autofix**, only when the user asks for it with the invocation ("autofix", "fix what holds up"): instead of the report, work through [`TRIAGE.md`](TRIAGE.md) — baseline, triage, recheck, report.

Applying, when the user picks: read [`TRIAGE.md`](TRIAGE.md) — baseline, settle any pick still marked **unverified**, make those changes, recheck and report.
