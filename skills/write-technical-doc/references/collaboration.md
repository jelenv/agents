# Multi-agent collaboration

You stay the **lead** and own **ground truth** and files on disk. Helpers run **read-only** so only the lead edits the repository; reuse the same helper thread for follow-up passes, and settle each helper thread once its output is integrated.

## Delegated writer

A second model or thread drafts or polishes the prose while you hold the ledger.

### Brief

The writer starts cold, so write the brief to `/tmp/write-technical-doc/<slug>.md` when the ledger is large (otherwise inline) and include everything:

- The purpose, both readers, and the decision or action the document leads to.
- Absolute paths to `writing-for-humans/SKILL.md`, this skill's `SKILL.md` ("Draft to the shape"), the chosen shape file, the target's conventions file and, when revising, the existing document with the passages that are final.
- The complete ledger, spelled out: every URL, file path, symbol, version, number, date and quote with its status, every explicit unknown, and every boundary with its reason.
- Whether the writer can open the repos and sources itself or works from the brief alone.
- Where the result goes: returned inline in the writer's reply.
- The return contract below, verbatim.

### Return contract

The writer returns the draft plus an **editorial note** with three lists, each stated as "none" when empty:

1. Every claim, number, name, example, analogy or link in the draft that the brief does not contain, with where it came from (memory, or a named source the writer opened).
2. Every ledger entry left out or merged, and every place where the wording makes a claim stronger or weaker than its status.
3. Every place the writer was unsure what a fact meant.

### Verify the return

- List 1: check each item against a source. It joins the ledger with a status, or it leaves the draft. A comparison or analogy has no source: keep it only when its callout fails without it.
- List 2: restore each entry, or accept the change deliberately.
- List 3: resolve from the sources and correct the passage.
- Independently of the note, extract every path, symbol, version, number, URL and quote from the draft and match each to the ledger. Anything unmatched is a list 1 item the writer missed.

Done: every item in the three lists resolved; every extracted reference matched to the ledger; helper thread settled. Then run step 4 of `SKILL.md` on the result as if you had drafted it.

## Cold doc review

A fresh model or thread reviews the finished draft blind to catch gaps the author missed.

### Brief

Write the brief inline, or to `/tmp/write-technical-doc/<slug>-review.md` when the ledger is large: the draft path, the ledger, the chosen shape file, and the review contract:

- Run a blind **PM pass** (per `SKILL.md`, plus whether takeaway, decisions and urgency are sharp without the glossary) and an **Engineer pass** (missing constraints, failure modes, unsupported claims, broken cross-checks from the shape file, unclear implementation boundaries).
- Report concrete findings with location and why each matters; the lead applies accepted edits.

### Triage

Verify each finding against the ledger or source before editing. Apply findings that hold up, reject false positives with a brief reason, and settle the reviewer thread.

Done: every finding triaged against ground truth; accepted edits applied and re-checked under step 4; reviewer thread settled.
