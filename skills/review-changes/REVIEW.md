# Review scope, passes and findings

## Scope

Default is uncommitted; the other scopes only when the user asks for them. Done when you hold one diff command and the complete list of untracked files.

- Uncommitted (default): `git --no-pager diff --color=never HEAD -- <paths>` (staged and unstaged), and the untracked files by path.
- Branch (everything the branch would merge into master/main): `git fetch origin`, then `git --no-pager diff --color=never $(git merge-base origin/<mainline> HEAD)`. It diffs the working tree, so commits and uncommitted work land in one diff; add the untracked files and `git log --oneline <merge-base>..HEAD` for the commit story. Mainline from `origin/HEAD`.
- Hosted PR: check it out (or use its worktree) and review it as a branch, with the PR's target branch as mainline; the host's CLI (`gh pr view`, `az repos pr show`, `tea pulls`) gives the target, description and existing comments.

## Review passes

First read the repo's `AGENTS.md` / README, then the full touched files and their callers, until you can state what the change does and why. Run every pass over the whole scope — even when Design points to `Rethink`, because the user may overrule and later passes often supply the evidence. A pass is done when it has covered every touched file and ends in findings or an explicit "nothing found". Settle uncertain semantics with cheap real experiments: a scratch script, a focused test run, a local server hit with real requests.

1. **Design** — the approach fits the codebase it lands in. List the decisions the change makes: where new logic and state live, which mechanism it adds or extends, what shape it persists or exposes. Hold each against the nearest **precedent** in the repo (grep how neighbouring features solve it): logic in the layer that owns it, one owner per piece of state, the shared mechanism extended rather than special-cased or rebuilt beside it, the cause fixed rather than the symptom, and a **one-way door** (schema, wire or public shape) the next foreseeable change can live with. A finding survives a perfect implementation and names the precedent or constraint it breaks — **worth doing** or not written. Done when every decision ends "fits" or a finding, or the pass notes the change makes no such decision.
2. **Bugs** — wrong behaviour on any path: edge cases, error handling, concurrency, security, compatibility.
3. **Simplification** — the same behaviour with less: dead or duplicated code, needless indirection, seams only tests use, logic an existing helper, library or framework feature already covers, branches that collapse, redundant or derivable state, a simpler data shape. Plus **slop**: narrating comments and logging, defensive checks and `try`/`catch` on trusted paths, casts that only silence the type checker, nesting an early return flattens, naming and error handling that drift from the surrounding code.
4. **Efficiency** — the same behaviour, cheaper: redundant I/O, queries or network calls, N+1 patterns, repeated work in loops, independent operations run sequentially, avoidable allocations, blocking calls on startup or hot paths. Each finding names the cost it saves and whether that path is hot enough to matter.
5. **Tests** — each test guards a real behaviour or regression. Check every touched test against the Junk patterns in [`test-audit`](../test-audit/SKILL.md); a match is a finding unless that skill's Retention bar names the contract it guards.

## Findings

Open with a one-line **summary** of what the change does. Then the findings, numbered F1, F2, … and ranked by severity within each pass; each carries `file:line`, the failure or cost it addresses, a concrete diff (or alternative shape for Design), a verdict **worth doing** or **nitpick**, and **unverified** when not proven. Close with the overall **verdict**, one line:

- `Ship` — no worth-doing findings.
- `Ship after fixes: F1, F3` — the approach holds; the listed findings come first.
- `Rethink: F1 — <reason>` — F1 is a Design finding whose fix replaces the approach.
