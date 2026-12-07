# Agents

Skills I use when working with agents. Each skill is a set
of instructions in a `SKILL.md` file that a coding agent reads when you invoke it.

## Choose a skill

- [review-changes](skills/review-changes/SKILL.md) reviews uncommitted changes (the default), a whole branch, or a pull request across five passes: design, bugs, simplification, efficiency, and test value. By default it reports numbered findings with a verdict (Ship, Ship after fixes, or Rethink) and edits only the findings you pick; with `autofix` it triages and applies what holds up (stopping before editing if a Rethink finding holds).
- [review-design](skills/review-design/SKILL.md) runs a read-only architecture and design review of a proposal, plan, PR, branch, or uncommitted changes. It checks one-way doors against the codebase and constraints, weighs them against a concrete rival design, and returns a verdict (Proceed, Proceed with changes, or Rethink).
- [simplify-optimize](skills/simplify-optimize/SKILL.md) relentlessly debloats uncommitted changes, a branch, or a pull request across six passes (reuse, simplification, comments, efficiency, altitude, and junk tests) while keeping behaviour unchanged. It checks tests before and after and applies fixes straight away.
- [deep-review-pr](skills/deep-review-pr/SKILL.md) follows the code beyond the diff to check the root cause, assess the fix, and identify what remains unproven. It also handles reviews of local, uncommitted changes.
- [test-audit](skills/test-audit/SKILL.md) checks whether tests catch meaningful regressions. Use it when writing tests or auditing an existing suite. It includes a guide for auditing a whole subsystem.
- [rebase-on-main](skills/rebase-on-main/SKILL.md) rebases the current branch onto the repository's mainline, works through conflicts, and validates the result. It stops before pushing.
- [writing-for-humans](skills/writing-for-humans/SKILL.md) writes or revises documentation, explanations, emails, and other practical prose for human readers, cutting marketing language, dense checklists, and AI-sounding filler.
- [write-technical-doc](skills/write-technical-doc/SKILL.md) writes or revises substantial technical documents (RFCs, architecture specs, assessments, migration plans) with a verified fact ledger, clear structure for outside readers, and exact references engineers can build from.

## Other useful skills

- [security-audit](https://github.com/cloudflare/security-audit-skill) from Cloudflare audits a codebase for vulnerabilities across real trust boundaries, validates each candidate with a fresh agent, and writes a structured report.

## Install a skill

Copy the whole skill directory into your agent's skills directory. Keep its
supporting files and license together.

For example, run this from the repository root to install `test-audit` for Claude Code:

```sh
mkdir -p ~/.claude/skills
cp -R skills/test-audit ~/.claude/skills/
```

Then ask your agent to use `test-audit`. Installation paths and invocation syntax vary by agent.

`review-changes` uses `test-audit` for its test pass, `simplify-optimize` uses both `review-changes` and `test-audit`, and `review-design` uses `review-changes` for code-backed git/PR scopes (proposals work standalone). `write-technical-doc` builds on `writing-for-humans`. Install paired skills together.

## Credits

[test-audit](skills/test-audit/SKILL.md), including its campaign guide, comes from
[OpenClaw](https://github.com/openclaw/openclaw/tree/main/.agents/skills/test-audit).
I adapted it to use each repository's own tools and validation commands.

[deep-review-pr](skills/deep-review-pr/SKILL.md) is adapted from
[github-deep-review by Peter Steinberger (steipete)](https://github.com/steipete/agent-scripts/blob/main/skills/github-deep-review/SKILL.md). I added branch, worktree, and local-change review workflows and removed reliance on a specific hosting service.

`review-changes`, `review-design`, `simplify-optimize`, `rebase-on-main`, `writing-for-humans`, `write-technical-doc`, and my changes to the adapted skills are available under the root [MIT license](LICENSE).

Keep the applicable license notices when copying or redistributing these skills.
