---
name: write-technical-doc
description: Write or revise a substantial technical document (RFC, architecture spec, assessment, migration plan, technical brief) that a reader outside the subsystem can follow and an engineer can build from.
disable-model-invocation: true
---

# Write Technical Doc

One document, two readers. The **outside reader** is a technical PM or an engineer from another team who knows software in general (HTTP, databases, tokens, certificates) but not this subsystem; they read top to bottom and leave with the **takeaway** and the decisions asked of them. The implementing engineer uses the document as a **blueprint**: exact enough to build or operate from without repeating the investigation.

This skill adds evidence discipline, document shape and the two-reader bridge on top of `writing-for-humans` and the target repo's conventions. A short piece (email, PR description, simple runbook) needs only `writing-for-humans`.

## 1. Frame the document

- Read [`../writing-for-humans/SKILL.md`](../writing-for-humans/SKILL.md) in full; it governs every sentence of the document.
- Find where the document lands. For a repo or wiki, read that target's conventions file (`AGENTS.md`, `CLAUDE.md` or a contributing guide) and two existing documents of the same kind. They decide format, links, attachments, diagram format and metadata.
- Choose the shape by what the reader must do, and read its file before outlining:
   - choose or approve a design, then build it: [`references/shape-design.md`](references/shape-design.md)
   - understand where things stand and what to do about it: [`references/shape-assessment.md`](references/shape-assessment.md)
- When the document already exists, read all of it, plus its `git log` and uncommitted diff. Existing text is reviewed text: hand edits, deliberate omissions and recorded decisions stand, and you edit in place, passage by passage. A passage changes when the ledger contradicts it or the request covers it; any other improvement you see becomes a proposal in the hand-over.

Done: `writing-for-humans` and one shape file read; target conventions read, or the target confirmed to have none; both readers and the decision or action the document leads to named; an existing document read in full with its history.

## 2. Establish ground truth

Build the **ledger** before drafting: one entry per fact the document will rest on, with its source and exactly one status. The ledger is working material; the document shows its results.

- **verified in code:** you opened it this session. The entry holds repo, path, symbol or setting, and version or commit.
- **verified live:** you observed it on a running system this session. The entry holds the command or query, the environment and the date.
- **published:** a named source states it. The entry holds the URL, the date, and the exact wording of anything that will be quoted.
- **needs live check:** the answer depends on deployed configuration, production data or a third party. The entry holds what to check and the command, setting or person that answers it.
- **inference:** reasoned from other entries or from a source's wording. The entry holds what it rests on.

Fill it this way:

- List every area the subject touches: components, repos, deployment modes, platforms, hardware generations. Inspect each one, or enter it as uninspected with the reason. When fanning out across repos or sources to helper agents, require each helper to return structured ledger entries (source, status, exact paths and versions); helper rules live at the top of [`references/collaboration.md`](references/collaboration.md).
- Open the source for every path, symbol, version, default and number. A fact from memory, from the request or from an earlier draft is a lead: it stays `inference` until you have opened its source.
- When revising, every factual statement already in the document is a ledger entry: re-verify each and note where reality has moved.
- Enter the boundaries: what the document leaves out and what the plan deliberately avoids, each with its reason.

Done: every area inspected or entered as uninspected; every entry has a source and one status; every `needs live check` says how to check; every quote copied from its opened source; every boundary has a reason.

## 3. Draft to the shape

Write the sections in the shape's order, from the ledger. A fact that turns up while drafting enters the ledger first.

**Delegated writer requested:** read [`references/collaboration.md`](references/collaboration.md) ("Delegated writer") before handing anything over; it replaces solo drafting for this step.

### For the outside reader

- **Takeaway first.** The opening answers what happened or is proposed, whether anything is urgent, and what is asked of the reader, in words that need no glossary.
- **Inline callouts.** Where a decision depends on a mechanism the outside reader cannot follow from the exact text alone, add a blockquote after that paragraph or list. Skip it when the paragraph is already plain. The exact text around a callout stays exact.
   - Title: `**In short: <why or how ..., as that reader would ask it>**`.
   - Length: three to five sentences, each around 25 words.
   - Content: the mechanism through the system's own parts, linked causally (because, so, which is why), under the same names the body and glossary use.
   - Self-contained: readable without the paragraph above or the glossary; unintroduced acronyms described in passing.
   - Literal: use a comparison only when the callout fails without it, and only with technology the reader already uses.
   - Plain text: no code formatting; product, protocol and algorithm names are fine.
- **Glossary written for this document.** Each acronym and term of art the outside reader would stop at, defined as it is used here, with the component or repo it names. Place it at the end, in the slot the shape gives it, so the takeaway runs straight into section 1. When the body uses glossary terms without expanding them at first use, add a one-line link to the glossary directly below the takeaway.

### For the engineer

- **Citations another checkout can follow:** `repo: path` plus the symbol, setting or command, and exact versions.
- **Status in plain words.** Verified facts read as statements with their citation. A `needs live check` item says so and carries the command or the place to look. Inference is announced as inference, per section or per sentence, with what it rests on. State once, beside the findings, the date and method behind them and what was left unchecked.
- **Mechanisms with their limits:** for each thing the document recommends, what it requires, the conditions under which it fails, and what happens then.
- **Runnable commands:** fenced, copy-pasteable, with the tool version they need and how to read the output. Run read-only local checks to confirm the command and output format; ask before hitting production or external endpoints, and mark unrun commands plainly.
- **A diagram for every flow crossing three or more actors or components,** in the format the target's existing documents use, with names identical to the text and glossary.

Done: every shape section written, or dropped with a reason for the hand-over; every ledger entry used or consciously left out.

## 4. Verify

- **PM pass:** reading only the opening, the headings and the callouts yields the takeaway and every decision or action asked of the reader. Every callout holds against the mechanism it simplifies, stands alone without the paragraph above it, and adds clarity that paragraph does not already give.
- **Engineer pass:** every recommendation, phase or action names where it applies (repo, path, component) and its constraints; every flow crossing three or more actors has a diagram whose names match the text; every command was run or is marked unrun.
- **Ledger pass:** every factual sentence traces to an entry, and its wording matches the entry's status.
- **Reference pass:** every path and symbol exists, every version and number matches its source, every link resolves, every quote is verbatim.
- **Terms pass:** every acronym in the body is in the glossary or expanded at first use; every glossary entry is used; a body that relies on the glossary links to it directly below the takeaway.
- **Target pass:** the target's conventions are applied; the diff holds only this document, its attachments and its navigation entries; when revising, the diff shows only passages the ledger or the request justified.

**Cold review requested:** read [`references/collaboration.md`](references/collaboration.md) ("Cold doc review") and triage its findings before handing over.

Done: all six passes clean, or each remaining failure listed for the hand-over; any requested cold review triaged.

## 5. Hand over

Report where the document is, then what its reader cannot see: the open `needs live check` items, the inferences its conclusions rest on, areas left uninspected, shape sections dropped, and proposals for passages you left alone.

Done: every such item is in the report, or the report says there are none.
