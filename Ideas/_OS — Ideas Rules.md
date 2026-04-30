---
type: governance
status: evergreen
domain: governance
tags: [os, ideas, governance, local-os]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Ideas Zone — Local OS

> **This is a governance file. Do not process as content.**

---

## Zone Purpose

`Ideas/` is the compounding engine. Every atomic insight lives here. Ideas link to other ideas. Over time, clusters emerge. Clusters become Maps. Maps inform Projects and strategy.

This zone should feel alive. If ideas aren't being added and linked regularly, something is broken upstream (likely the inbox isn't being processed).

---

## Note Format

Every idea note in this zone:

1. **Title:** A single declarative statement, not a question. "Frameworks compound value faster than tactics." Not "Do frameworks compound?"
2. **Body:** Minimum 3 sentences. One to state the idea, one to explain it, one to complicate it.
3. **Links:** Minimum 3 `[[wikilinks]]` to other ideas, frameworks, or projects
4. **Frontmatter:** Full schema, `type: zettel`, `status: seed | growing | evergreen`

---

## Status Lifecycle

- `seed` — just captured, minimal enrichment
- `growing` — 3+ links, has been enriched at least once
- `evergreen` — stable, well-connected, referenced by other notes

---

## Compounding Rule

If 3+ ideas share a theme with no Map → create a Map in `Maps/` and link all three.
The agent running `/vault-process` should flag this automatically.
