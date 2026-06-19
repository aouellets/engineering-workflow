# Engineering Workflow

**The git, review, and release workflow every senior engineer already uses.** — built in-house by [Skill&nbsp;Me](https://skillme.dev).

Commit messages, PR descriptions, changelogs, readmes, code review, TypeScript strict mode, and TDD — the core workflow skills that separate professional engineers.

⭐ **If this is useful, star the repo** — it's how we gauge what to build next.

## Install

- **From the catalog:** [skillme.dev/pack/engineering-workflow](https://skillme.dev/pack/engineering-workflow) — install the whole pack into Claude in one step.
- **With the skills CLI:** `npx skills add aouellets/engineering-workflow`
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
