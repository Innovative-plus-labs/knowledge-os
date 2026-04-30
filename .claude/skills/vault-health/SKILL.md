# Vault Health Skill

> Weekly diagnostic that surfaces gaps, dead zones, stale notes, and what's compounding vs. rotting. Returns a gap report — not silence.

---

## Trigger

User types `/vault-health` or when a weekly review ritual is due.

---

## What This Skill Checks

Seven diagnostics, in order of impact.

---

### Diagnostic 1: The Write-Only Check

**Question:** Are ideas getting enriched or just captured?

Scan `Ideas/` for notes with `status: seed` that haven't been updated in 30+ days.
These are captures that never graduated.

Report: count and list the top 5 oldest unupdated seeds.

Action to suggest: "Pick one and enrich it now — minimum 3 wikilinks + one paragraph synthesis."

---

### Diagnostic 2: The Orphan Check

**Question:** Are there notes with no incoming links?

Scan all notes for files with zero wikilinks pointing to them (these can't be found via graph).

Report: count and list orphans by zone.

Action to suggest: "Add each orphan to a relevant Map, or archive it."

---

### Diagnostic 3: The Dead Zone Check

**Question:** Which vault zones haven't been touched in 30+ days?

Check `updated:` frontmatter across all zones: Ideas/, Projects/, Content/, Research/, Learning/, Portfolio/.

Report: zones with no activity in the last 30 days.

Action to suggest: "Flag dead zones — is this intentional (parked) or neglected?"

---

### Diagnostic 4: The Stale TTL Check

**Question:** Are there TTL-indexed items past their expiry?

Scan `OS/` for any TTL index files. Check expiry dates.

Report: list expired items with their original source.

Action to suggest: "Re-fetch or archive these — stale data is worse than no data."

---

### Diagnostic 5: The Tag Fragmentation Check

**Question:** Are tags drifting from the glossary?

Scan all frontmatter `tags:` fields across the vault.
Compare against `Tags/Glossary.md` — find tags in use that aren't in the glossary.

Report: list of unregistered tags and how many notes use each.

Action to suggest: "Add these to Glossary.md with canonical definitions, or consolidate duplicates."

---

### Diagnostic 6: The Provenance Break Check

**Question:** Are there notes with no `spawned_from` or `source` where one is expected?

Scan non-organic notes (anything not `source_type: organic`) for missing provenance fields.

Report: count and sample of notes with broken provenance chains.

Action to suggest: "Fill the receipt — every idea needs to be traceable."

---

### Diagnostic 8: The Agent Artifact Audit

**Question:** Are agents leaving unregistered or unreviewed files behind?

Check `OS/Agent_Artifacts_Manifest.md` for:
- Rows with `status: needs-review` older than 14 days
- Any file tagged `#agent-artifact` in the vault that has no row in the manifest (unregistered)
- Any `#paul-artifact`, `#seed-artifact`, or `#nanobot-artifact` files in unexpected locations (outside `Workbench/`, `Maps/Tools/`, or `.claude/`)

Also scan for these common agent clutter patterns:
- `PLANNING.md` files outside `Workbench/` or project folders
- `apps/` directories at vault root or random locations
- Empty or stub `SKILL.md` files in `.claude/skills/`
- Auto-cloned repos with no corresponding manifest entry

Report: list of unregistered artifacts + needs-review backlog older than 14 days.

Action to suggest: "Review these artifacts — adopt (keep + tag `#adopted`) or quarantine (tag `#quarantine`, delete after 7 days)."

---

### Diagnostic 7: The Output Feedback Check

**Question:** Is anything that moved from `Content/` to published coming back as signal?

Check `Content/06_Posted/` (or equivalent end-of-pipeline stage) for notes that don't have a `results` or `performance` section.

Report: count of published content with no feedback loop.

Action to suggest: "Add a results field to posted content — did it land? What did you learn? Feed it back."

---

## Output Format

```markdown
# Vault Health Report — YYYY-MM-DD

## Summary Score

| Diagnostic | Status | Count |
|-----------|--------|-------|
| Write-Only Seeds | 🟡 / 🔴 | N stale |
| Orphan Notes | 🟡 / 🔴 | N orphans |
| Dead Zones | 🟢 / 🟡 | N zones inactive |
| Stale TTL Items | 🟢 / 🔴 | N expired |
| Tag Fragmentation | 🟡 / 🔴 | N unregistered tags |
| Provenance Breaks | 🟢 / 🟡 | N missing receipts |
| Output Feedback | 🟡 / 🔴 | N published without results |
| Agent Artifact Audit | 🟡 / 🔴 | N unregistered / N stale needs-review |

**Overall:** 🟢 Healthy / 🟡 Needs Attention / 🔴 Action Required

---

## Priority Actions (Top 3)

1. [Most impactful fix]
2. [Second]
3. [Third]

---

## Full Diagnostic Detail

[one section per diagnostic with the lists]
```

---

## After the Report

Save the report to `OS/Vault_Health_YYYY-MM-DD.md`.

Append a one-line entry to `OS/Sessions/Sessions_Log.md`:
`YYYY-MM-DD — /vault-health: [N] issues found, [N] priority actions flagged`

Ask the user: "Want to fix any of these now, or schedule for next session?"

---

## Cadence

Run weekly. If the user hasn't run `/vault-health` in 14+ days and they open a session, suggest: "It's been [N] days since the last health check. Want to run `/vault-health` before we start?"
