---
type: governance
status: evergreen
domain: governance
tags: [os, inbox, governance, local-os]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Inbox Zone — Local OS

> **This is a governance file. Do not process as content.**

---

## Zone Purpose

The `Inbox/` zone is the capture buffer. Everything raw comes here first. Nothing stays here permanently. The inbox is a queue, not a library.

**Rule:** If it's been in `Random_Notes/` for more than 7 days, something is wrong. Run `/vault-process`.

---

## Sub-folders

| Folder | Purpose |
|--------|---------|
| `Random_Notes/` | All raw captures — voice memos, IG saves, links, thoughts |
| `Random_Notes/Archive/` | Processed notes (moved here after `/vault-process`) |

---

## The `_OS — Session Handoff.md` File

This file lives here and tracks session state across sessions. Claude reads it at the start of every session. It is the single source of truth for "what's pending."

Format: see the template in this folder.

---

## Rules for Raw Notes

1. Dump fast — capture quality beats organization quality at intake
2. Frontmatter is minimal at capture: just `status: raw` and `tags: [raw]`
3. Full classification happens at `/vault-process` — not at capture
4. Never file raw notes directly into Ideas/ or Projects/ — they go here first
