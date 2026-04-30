# Contributing to knowledge-os

This project is built in public. Contributions welcome.

---

## What We're Looking For

**Persona configs** — new starter personas beyond Creator/Consultant/Researcher. A `Founder` persona, an `Educator` persona, a `Investor` persona. Each needs an `_OS — [Persona] Config.md` that adjusts the vault-onboard interview and Core/ file defaults for that archetype.

**Domain tag packs** — additions to `Tags/Glossary.md` for specific domains (finance, healthcare, education, real estate). These get imported at onboard time when the user picks their domain.

**Skill improvements** — PRs against any of the 5 core skills. Especially welcome: better review ritual mechanics, mobile capture workflows, and output feedback loop enhancements.

**Bug reports** — if you followed the setup and something in the OS logic doesn't work as described, open an issue with the exact behavior and what you expected.

---

## How to Contribute

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-thing`
3. Make changes
4. Test them: actually run the vault locally, run `/vault-onboard`, confirm the skill works
5. PR with a description of what you changed and why

---

## Standards

- Governance files (`_OS*.md`) must follow the existing format
- Skills must follow the existing SKILL.md structure (trigger, steps, DO NOT section)
- New tags must be added to `Tags/Glossary.md` with a category and description
- No AI-generated filler in docs — be direct, be specific

---

## What We Don't Want

- Generic "productivity system" advice that isn't wired into the OS
- New folders without a governance `_OS*.md` file
- Skills that don't have a DO NOT section (every skill needs guard rails)
