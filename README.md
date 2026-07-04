# Engineering Workflow

**For engineers using Claude: from test-first code to review, clean commit, PR & release.** — built in-house by [Skill&nbsp;Me](https://skillme.dev).

Reach for this when you want the craft around a change to stay disciplined instead of rushed. It runs the whole arc: write code test-first and keep the types honestly strict, self-review the diff systematically, then turn it into a clean conventional commit, a reviewer-ready PR description, and the changelog and README updates a release needs — so the parts engineers get judged on come out consistent rather than improvised at the end.

⭐ **If this is useful, star the repo** — it's how we gauge what to build next.

## Install

- **From the catalog:** [skillme.dev/pack/engineering-workflow](https://skillme.dev/pack/engineering-workflow) — install the whole pack into Claude in one step.
- **With the skills CLI:** `npx skills add SkillMedev/engineering-workflow`
- **Manually:** copy any `skills/<slug>/SKILL.md` into your Claude skills directory.

## Skills in this pack

- **[Git Commit Writer](aouellets)** — Generates conventional commit messages from diffs with scope, breaking change flags, and issue refs. _(external — see source)_
- **[PR Description Writer](aouellets)** — Turns a git diff into a structured pull request description with motivation, changes, and test plan. _(external — see source)_
- **[Changelog Generator](skills/changelog-generator/SKILL.md)** — Generates a Keep a Changelog formatted CHANGELOG.md from git history and PR titles.
- **[README Generator](aouellets)** — Generates a complete, professional README from a codebase scan — badges, usage, API docs, contributing guide. _(external — see source)_
- **[Code Review Checklist](skills/code-review-checklist/SKILL.md)** — Comprehensive pull-request review across correctness, security, performance, and developer experience.
- **[TypeScript Strict Mode](skills/typescript-strict/SKILL.md)** — Enforces TypeScript strict mode discipline — no any, explicit return types, exhaustive switches.
- **[TDD Expert](skills/tdd-expert/SKILL.md)** — Enforces Red-Green-Refactor discipline: write the failing test first, then the minimum code to pass it.
- **[Karpathy Behavioral Rules](https://github.com/multica-ai/andrej-karpathy-skills)** — Four hard rules that stop Claude from silently over-engineering, making wrong assumptions, or touching code it was never supposed to. _(external — see source)_

## License

MIT — see [LICENSE](LICENSE). Skills are portable `SKILL.md` files; the canonical
copies live in the [Skill&nbsp;Me catalog](https://skillme.dev).
