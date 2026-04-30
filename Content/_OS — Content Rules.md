---
type: governance
status: evergreen
domain: governance
tags: [os, content, governance, local-os]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Content Zone — Local OS

> **This is a governance file. Do not process as content.**

---

## Zone Purpose

`Content/` is the publishing pipeline. Ideas enter at stage 00 and exit at stage 06. Each stage has a gate. Nothing moves to the next stage without meeting the previous stage's standard.

---

## The 7-Stage Pipeline

| Stage | Folder | What happens |
|-------|--------|-------------|
| 00 | `00_Ideas/` | Raw idea captured — no filtering |
| 01 | `01_Research/` | Fact-checking, examples gathered |
| 02 | `02_Scripted/` | Full script or outline written |
| 03 | `03_Recorded/` | Video/audio recorded |
| 04 | `04_Edited/` | Edited, thumbnail created |
| 05 | `05_Scheduled/` | Queued for publish |
| 06 | `06_Posted/` | Live — add results field after 7 days |

---

## Content Production Gate (4 Steps)

**Before writing any script or caption:**

1. **Voice Gate** — Read `Core/voice.md`. Does this idea match the voice? If voice.md is missing: stop and rebuild it.
2. **Hook Gate** — Generate 3-5 hook options before writing. Never auto-pick — let the creator choose.
3. **Humanize Gate** — Before delivering any written draft, run a humanization pass. Remove AI tics, uniform paragraph patterns, em-dashes, throat-clearing.
4. **Score Gate** — Before moving to `05_Scheduled/`: compare to your best-performing past content. Flag drift.

---

## Results Tracking

Every note in `06_Posted/` must have a `results` section added 7 days after posting:

```markdown
## Results (7 days)

- Views/reach: [N]
- Engagement: [rate]
- What worked: [observation]
- What to try next: [one idea]
```

This feeds the output feedback loop. Without it, you're posting blind.
