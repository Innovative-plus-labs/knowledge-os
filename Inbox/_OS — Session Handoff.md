---
type: governance
status: evergreen
domain: session-handoff
tags: [session, handoff, pickup]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Session Handoff

> Claude reads this file at the start of every session. Keep it current.

---

## Current State

**Status:** Fresh install — run `/vault-onboard` to initialize.

**What's pending:**
- [ ] Run `/vault-onboard` to generate Core/ files

---

## How to Use This File

At the end of every session, run `/save-session`. It updates this file automatically.

If you're working manually, append a new entry using this format:

```markdown
---

## Session Log Entry (YYYY-MM-DD HH:MM)

**What was worked on:** [1 line]

**What got done:**
- [bullet]

**What's blocked:**
- [bullet or N/A]

**What's next:**
- [ ] [task]

---
*Updated: YYYY-MM-DDTHH:MM:00*
```

---

*Session Handoff initialized: YYYY-MM-DD*
