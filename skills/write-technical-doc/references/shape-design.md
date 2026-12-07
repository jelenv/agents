# Shape: design, RFC, implementation blueprint

The reader must choose or approve a design and then build it. Sections run in this order; rename or merge them to fit the subject and the target's conventions.

1. **Header:** status (draft, in review, accepted), date, related work items and documents.
2. **Takeaway:** one short paragraph with the problem, the recommended direction and the decisions asked of the reader.
3. **Context and problem:**
   - the problems as the people who have them describe them, numbered so later sections can refer to them;
   - the drivers (customer feedback, regulation, deadlines, platform changes) with their identifiers;
   - the **non-negotiable constraints**: every deployment mode, environment and operating condition any solution must work in.
4. **Current state:** per component, what exists today, from verified entries: paths, symbols, versions, defaults. Give what already does part of the job the same care as the gaps a design would trip over.
5. **Rejected approaches:** each alternative a reader is likely to propose, with reasons specific enough to settle it, and the option that takes its place.
6. **Options:** one subsection per viable option, all with the same parts: how it works (with its diagram), what it requires in each component, pros, cons, and the cases it cannot cover.
7. **Comparison matrix:** options as columns, criteria as rows. Every numbered problem and every non-negotiable constraint is a row, including rows where all options score alike; add a row for effort.
8. **Recommended architecture:** what all options share, the contracts (data shapes, validation rules, invariants), lifecycle and migrations.
9. **Corner cases and accepted compromises:** for each constraint and failure condition, what happens and which compromise the design accepts.
10. **Recommended direction:** phases ordered so each delivers value alone. Each phase lists its changes per component and the result afterwards; a later phase states the condition that triggers it.
11. **Open decisions:** numbered questions for the reader, each with its options and what each one costs or unlocks.
12. **Glossary.**

Cross-checks: every constraint from 3 appears in 7 and 9; every option in 6 is a column in 7; every phase in 10 points at the sections that specify it; every question in 11 is one the evidence could not settle.
