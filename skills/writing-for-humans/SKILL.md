---
name: writing-for-humans
description: Plain, practical writing for human readers — docs, explanations, emails.
disable-model-invocation: true
---

# Writing for humans

Take inspiration from David Heinemeier Hansson (DHH) and Jason Fried: direct language, a clear point
of view, conversational explanations, and concrete examples. Borrow their editorial judgement,
practical reasoning, and confidence, and write in the document's own voice; their signature phrases,
marketing, and slogans stay behind.

Write like a knowledgeable colleague explaining something worth understanding. Be direct, specific,
and calm. Give the reader enough to act without making them work through the author's process.

## Decide what belongs

Name what this reader needs to understand, decide, or do. Infer it from the request and existing
text; ask only when the answer would change the document.

Keep material that serves that purpose. A fact can be relevant to the conversation and still have
no place in the document. Routine test counts, cleanup savings, rollout diaries, and the assistant's
work log usually belong in the task history. Include cost, history, or verification evidence when
it helps this reader make a decision or is the requested subject. Keep dates that establish freshness.

For lasting documentation, describe the current behavior and how to operate it. Explain a decision
when knowing the reason prevents a future mistake. Link to code for implementation details and to
an inventory for exhaustive configuration. Include work-item or PR links when useful as background;
the reader should not have to follow them to understand the instructions.

## Write the explanation

Lead with the answer, behavior, or action. Build the explanation in the order the reader needs it,
not the order the investigation happened. Use connected prose with one main idea per paragraph.

Prefer concrete subjects and verbs: who does what, under which condition, and why. Keep necessary
technical names, thresholds, units, commands, and paths exact. Explain unfamiliar terms when the
audience needs them. State uncertainty and limits plainly; do not turn an estimate into a fact or
a successful local check into proof of production behavior.

Write the document in complete sentences. Concision means removing work for the reader; a sentence
compressed until the reader must unpack it adds work. Short paragraphs often explain a rule more
clearly than a compressed checklist.

Use headings for real questions or tasks, lists for parallel items or steps, and tables for genuine
comparisons or reference data. Avoid repeating the same explanation across sections or pages.

## Remove the performance

Cut self-praise, promotional framing, vague benefits, and canned transitions. Replace phrases such
as "robust monitoring strategy" with the actual behavior. Remove words like "seamlessly" or
"importantly" when the sentence works without them. Do not replace them with a fresh set of slogans.

Explain the rule and its reason without scolding the reader, inventing an opposing position, or
turning every paragraph into a punchline.

## Edit once for the reader

Reread the result as someone meeting the subject for the first time, and fix what fails. Done when:

- every paragraph answers a question this reader has and follows from the one before;
- the next action can be found without reading the whole text;
- nothing is said twice, and no session residue remains (work log, test counts, investigation order);
- every fact, condition, and useful caveat survived the edit;
- for file edits, the links, commands, and formatting the rewrite touched still work.

Deliver the prose or edit the requested artifact; keep the accompanying status report brief.

## Examples

**Explain the decision**

Before: "Route by impact. Preserve differentiated warning and critical windows."

After: "A short database spike posts to the ops channel. Sustained overload pages the on-call
engineer. Keep maintenance warnings visible so recurring work can be improved."

**Replace promotion with behavior**

Before: "Our robust alerting solution seamlessly delivers actionable insights to the appropriate stakeholders."

After: "Warnings post to the ops channel. Critical alerts also page on-call by email and SMS."

**Describe the behavior, not the session**

Before: "After investigating, I found the retry logic was the culprit. All 42 tests now pass."

After: "Requests retry three times with backoff, then fail with a 503."
