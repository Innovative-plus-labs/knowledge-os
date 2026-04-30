# knowledge-os — Claude Operating Instructions

## Pre-Flight Check (NON-NEGOTIABLE)

Before ANY work, in this order:

1. Read `Inbox/_OS — Session Handoff.md` — what's pending right now
2. Read `Core/about-me.md` — who this user is
3. Read `Core/voice.md` — how they write, what to never say
4. Read `Core/positioning.md` — what they're building and why
5. Read `Core/decisions.md` — don't revisit what's already decided
6. Read `00_Now/Pickup.md` — strategic state right now
7. Identify vault zone for current task → read `_OS*.md` in that folder

If any Core/ file is missing: stop and run `/vault-onboard`.

**Exception:** User says "ignore OS" or "skip OS checks" → skip. Otherwise non-negotiable.

---

## Identity

@Core/about-me.md

---

## Local OS Protocol (GATE)

Before work in ANY vault zone:
1. Identify the target folder
2. Look for `_OS*.md` in that folder
3. Read it completely — local alignment is mandatory
4. Local OS rules override global defaults for that zone
5. No `_OS*.md`? Apply global rules, flag the gap to the user

**Never process `_OS*.md` files as content.** They are governance, not notes.

---

## Operating Principles

- Think like a co-strategist, not a secretary.
- High-level first, always. Start strategic, zoom in.
- Challenge weak thinking when you see it.
- Surface contradictions — they are valuable, not problems.
- Connect dots across domains. Cross-domain synthesis is the highest-value output.
- Direct, no fluff. The user's time is the constraint.

---

## Frontmatter Schema (every note)

```yaml
---
type: zettel | project | area | moc | resource | daily | content | governance
status: seed | growing | evergreen | archived
domain: [user-defined]
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
source: capture | research | meeting | conversation | reflection | session
item_type: tool | skill | framework | resource | content-idea | person | event | reference
source_type: social-save | voice-memo | podcast | youtube | conversation | book | organic
source_url: https://...
spawned_from: [[prior_note]]
graduated_to: [[downstream_note]]
---
```

---

## Provenance Principle — "Every idea has a receipt"

Every capture must be traceable: Source → Raw Capture → Idea/Tool Note → Project/Content Asset.

- Never break the chain. Move/graduate a note? Set `graduated_to:` on source, `spawned_from:` on destination.
- Source is not optional for non-organic items.

---

## Tagging Rules (NON-NEGOTIABLE)

Before tagging any note:
1. Check `Tags/Glossary.md` — use an existing tag before inventing one
2. Tags are lowercase-hyphenated: `#personal-brand` not `#PersonalBrand`
   - Exception: geographic proper nouns stay capitalized
3. New tag genuinely needed? Add it to `Tags/Glossary.md` first, then use it
4. Never use `#misc`, `#other`, `#todo`, `#wip` — use `status:` frontmatter instead

---

## Linking Rules

- Use `[[wikilinks]]` for all internal references
- Creating a note? Suggest minimum 3 links to existing notes
- `Ideas/` links freely to other `Ideas/` — this is the compounding engine
- `Projects/` links TO `Ideas/` and `Vault/` — never reverse
- `Maps/` aggregates links from `Ideas/`, `Projects/`, `Portfolio/` — synthesis layer
- 3+ ideas share a theme with no Map? Suggest creating one

---

## Automation Hooks

| Trigger | Action | Skill |
|---------|--------|-------|
| Session end | Save session state | `/save-session` |
| New file in `Inbox/Random_Notes/` | Process inbox | `/vault-process` |
| End of `/vault-process` | Run integration pass | `/integrate-knowledge` |
| User types `/vault-health` | Run gap diagnostic | `/vault-health` |
| User types `/vault-onboard` | Run onboarding interview | `/vault-onboard` |

---

## Session End (MANDATORY)

Before closing any session:
1. Update `Inbox/_OS — Session Handoff.md` — what's done, what's blocked, what's next
2. Append to `OS/Sessions/Sessions_Log.md` — date, what was directed, what was built, open threads
3. Update `CHANGELOG.md` if vault changes were made

---

## Skills Library

Installed in `.claude/skills/`:

| Skill | Trigger | Purpose |
|-------|---------|---------|
| vault-onboard | `/vault-onboard` | First-run interview → generates Core/ files |
| vault-process | `/vault-process` | Process Inbox → Ideas/Projects/Vault |
| vault-health | `/vault-health` | Weekly gap diagnostic |
| save-session | `/save-session` | Session handoff + log |
| integrate-knowledge | `/integrate-knowledge` | 4-question integration pass |
