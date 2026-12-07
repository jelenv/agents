---
name: simplify-optimize
description: Debloat uncommitted changes, a branch or a PR — reuse, simplification, comments, efficiency, altitude, junk tests — applied straight away.
disable-model-invocation: true
---

# Simplify & Optimize

A **refactor**: the same behaviour with less code or less cost. No pick step: you triage your own findings and apply what holds up. Where review-changes weighs simplicity as one pass among four, here it is the whole job: **debloat**, relentlessly; good code is simple and elegant.

Scope and the base passes come from [`REVIEW.md`](../review-changes/REVIEW.md); baseline, triage, recheck and report from [`TRIAGE.md`](../review-changes/TRIAGE.md) — read both first.

## Steps

1. **Scope** — per REVIEW.md.
2. **Baseline** — per TRIAGE.md. A refactor proves itself against green tests: done when they are green, or the user has acknowledged the red ones you report.
3. **Passes** — all six below.
4. **Triage and apply** — per TRIAGE.md. Of two fixes, take the one that deletes more.
5. **Recheck** — per TRIAGE.md.
6. **Report** — per TRIAGE.md, plus the net line count (`git diff --shortstat`), the cost saved for each efficiency finding, the altitude findings left for later and the bugs noticed.

## Passes

REVIEW.md's Simplification, Efficiency and Tests passes, split into six and each held to a higher bar, over the **whole touched files**: debloat often sits beside the change (a helper it made dead, old comments, a duplicate next door). Each pass yields findings (`file:line`, the proposed change, **unverified** when not proven); step 4 applies them. Bugs you notice on the way are noted for the report, left unfixed.

1. **Reuse** — for new code, grep the shared/utility modules and neighbouring files for a helper that already does it; a hit is a finding: call the helper. Done when each new function has been searched for.
2. **Simplification** — every function, class and file in scope answers: can it be deleted, inlined or merged? Dead code, unused parameters, exports and config, wrappers that only forward, abstractions with one implementation, redundant or derivable state, copy-paste with slight variation, a simple flow fragmented across files. Plus the rest of REVIEW.md's slop list. Done when each unit has an answer.
3. **Comments** — a comment stays only when it says what the code can't: why, a gotcha, a contract. The rest is a finding: narration, restated names, commented-out code, stale TODOs. A comment explaining confusing code is a hint to simplify the code. Done when every comment in scope is kept for a reason or is a finding.
4. **Efficiency** — per REVIEW.md.
5. **Altitude** — each change fixes the cause at the right depth and in the right place: special cases layered on shared code call for the simpler, general change to the mechanism; a responsibility in the wrong layer moves; a god class splits. A move within the touched files is a finding to apply; a larger one is a finding for the report, skipped in step 4 as out of scope. Done when every change in the diff is judged: right depth and place, or a finding.
6. **Tests** — every touched test against the Junk patterns in [`test-audit`](../test-audit/SKILL.md): a match the Retention bar can't defend is a finding: delete it, or merge it into the sibling that already guards its behaviour. A lighter cut than test-audit: touched tests only, no new tests. Done when every touched test is cleared or a finding.
