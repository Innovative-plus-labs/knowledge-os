---
type: governance
status: evergreen
domain: governance
tags: [os, tags, governance, local-os]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Tags Zone — Local OS

> **This is a governance file. Do not process as content.**

---

## Zone Purpose

The `Tags/` folder is the shared vocabulary layer for the entire vault. It exists so:
- You can find any note by searching a meaningful tag
- Agents correctly tag new notes without inventing duplicate or inconsistent tags
- The tag system stays coherent as the vault grows

Without this, tags drift. That's wasted signal.

---

## Rules for Agents

**When creating or editing a note:**
1. Check `Tags/Glossary.md` first — use an existing tag before inventing a new one
2. New tag needed? Add it to `Tags/Glossary.md` first, then use it
3. Never invent tags that duplicate existing ones — consolidate, don't fragment
4. Tags are lowercase-hyphenated — `#personal-brand` not `#PersonalBrand`

**Tags that should NEVER exist:**
- `#misc` / `#other` / `#general` — too vague
- `#todo` / `#wip` — use `status:` frontmatter instead

---

## Files in This Zone

| File | Purpose |
|------|---------|
| `_OS — Tags Rules.md` | This file — governance |
| `Glossary.md` | Live tag dictionary |
