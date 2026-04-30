---
type: governance
status: evergreen
domain: governance
tags: [os, governance, local-os, core]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Core Zone — Local OS

> **This is a governance file. Do not process as content.**

---

## Zone Purpose

`Core/` holds the identity layer. These files tell Claude — and you — who this vault belongs to, how they think, and what's already been decided. Every session starts here.

**These files are the most important files in the vault.** Treat them accordingly.

---

## Files in This Zone

| File | Purpose | When to update |
|------|---------|----------------|
| `about-me.md` | Identity, audience, topic pillars | Major positioning shift |
| `voice.md` | Writing voice, tone, what to never say | After voice drift is noticed |
| `positioning.md` | What you're building and why | Quarterly or on strategic pivot |
| `decisions.md` | The "already decided" log | Every time a significant decision is made |

---

## Edit Gate

Before editing any Core/ file:

1. Ask: "Is this a genuine evolution or a mood?"
2. If genuine evolution: edit, update `updated:` date, note what changed
3. If mood: park it in `Inbox/Random_Notes/` for 48 hours first

**Decisions in `decisions.md` are never deleted — only superseded.** Add a new row, don't remove the old one.

---

## What Claude Does With These Files

Claude reads all Core/ files at session start (Pre-Flight Check). The content shapes:
- How it responds to questions
- What tone it uses in content drafts
- What it will and won't suggest
- What it treats as already settled

If a Core/ file is missing: Claude stops and asks you to run `/vault-onboard`.
