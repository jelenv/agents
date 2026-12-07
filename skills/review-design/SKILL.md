---
name: review-design
description: Design review of a proposal, PR, branch or uncommitted changes — grounded in the codebase, weighed against a rival; read-only.
disable-model-invocation: true
---

# Review Design

A **read-only** review of the design: its **one-way doors**, judged against the codebase and constraints, then weighed against a **rival**. A design finding survives a perfect implementation; what a better implementation would fix gets a one-line note in the report.

## Steps

1. **Target** — what the user named; else the proposal under discussion; else the uncommitted changes.
   - **Proposal** (plan, RFC, spec, ticket, chat): read it in full.
   - **Code**: the diff and untracked files per the matching scope in [`REVIEW.md`](../review-changes/REVIEW.md), plus the PR description when there is one. Reconstruct the design the code implements; that statement is what you review.
   Done when you have written the design in three sentences.

2. **Ground** — read the repo's `AGENTS.md` / README, the modules touched, their callers and storage/contracts. Done when you hold:
   - the **problem** in one sentence;
   - the **constraints**, each with its source (`file:line` or where stated; unstated ones tagged **assumption**), with **hard** constraints marked;
   - the nearest **precedents** in the codebase (`file:line`, the searches that found none, or "none" for greenfield);
   - every claim the design makes about the existing system, verified in code or logged as a finding.

3. **Decisions** — list the **one-way doors**: decisions whose reversal after shipping means a migration, a contract break or rewriting callers. Judge each through every lens below. A one-way door a thin proposal leaves undecided is an **open question** (`Q1`, `Q2`, …), not a finding. If the change makes no one-way doors, say so, skip step 4 and report `Proceed`. Done when every one-way door ends **holds** under every lens that applies (naming what supports it), a finding, or an **open question**.

4. **Rival** — steelman a concrete alternative differing in at least one one-way door. Pick **do less** (extend an existing mechanism, cut scope, or don't build it) as the rival when viable; otherwise pick the strongest genuinely different alternative and note in one line why **do less** fails. Compare both on step 2's constraints (on code-backed runs, include the cost of switching from the code that exists as a constraint). Done when the rival wins on at least one constraint and a winner is named — or, after two strawmen that win nowhere, you report "no credible rival" and what was tried.

5. **Report** — present:
   - the design (three sentences), the problem, and the constraints (**hard** and **assumption** marked);
   - findings numbered `D1`, `D2`, … ranked by impact: the one-way door, anchor (`file:line` or doc section), failure mode or next change made costly, concrete change to the design, severity (**blocking** — must resolve before building or merging — or **advisory**), and **unverified** when not proven;
   - **open questions** (`Q1`, `Q2`, …);
   - **rival** design, constraint-by-constraint comparison, and which wins;
   - any bugs noticed (code-backed runs, one line each);
   - the one-line **verdict**.
   Done when the report ends with a question: what do you want to adjust, or explore deeper?

## Lenses

- **Problem** — fixes the cause, not a symptom; smallest cut that solves it.
- **Ownership** — one owner per piece of state and invariant; logic in the layer that owns it; a seam only where something actually varies.
- **Contracts** — single source of truth; persisted, wire and public shapes fit callers and carry a migration path.
- **Failure** — only for decisions crossing a process, network or storage boundary: partial failure, retries, ordering, recovery.

## Verdict

- `Proceed` — no blocking findings, no open questions, and the current design beats the rival (or no one-way doors exist).
- `Proceed with changes: D1, Q1` — core direction holds; resolve the listed blocking findings and open questions before building or merging.
- `Rethink: <reason>` — the rival wins on the hard constraints (or beats the current design overall without losing a hard constraint), or a blocking finding has no fix inside the current design.
