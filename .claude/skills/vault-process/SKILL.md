# Vault Process Skill

> Processes raw notes from `Inbox/Random_Notes/` into the correct vault zones. Classifies, enriches, links, and logs. Ends with an integration pass.

---

## Trigger

User types `/vault-process` or drops a new file in `Inbox/Random_Notes/`.

---

## Step 1: Pre-flight

Read `Inbox/_OS — Session Handoff.md` to check if a previous process was interrupted.

Check `Core/about-me.md` exists — if not, stop and tell the user to run `/vault-onboard` first.

---

## Step 2: Collect Raw Notes

Read every file in `Inbox/Random_Notes/` that has `status: preserved` or `status: raw`.
Skip `_OS*.md` files — they are governance, not content.

For each file, note:
- File name
- Frontmatter fields (if any)
- Raw content
- Whether it has external URLs, repos, or references that need fetching

---

## Step 3: Classify Each Item

For each note, classify into one of:

| Classification | Where it goes | What to do |
|---------------|--------------|------------|
| **Atomic insight** | `Ideas/` | Rewrite as zettel, suggest 3 wikilinks to existing notes |
| **Project action** | `Projects/[project]/` or create new project note | Link to existing project if found |
| **Knowledge reference** | `Vault/` | Apply quality bar (is this worth keeping?), add full source |
| **Content idea** | `Content/00_Ideas/` | Extract audience signals, map to content funnel stage |
| **Tool or repo** | `Vault/Tools/` | Fetch README/docs if URL present, add to tool index |
| **Venture / product idea** | `Portfolio/` or `Parking_Lot/` | Gate: demand signal present? → Portfolio. Speculative? → Parking_Lot. |
| **Brainstorming raw** | `Brainstorming/` | Keep raw but add frontmatter + summary header |
| **Unclassifiable** | `Parking_Lot/` | Add `status: parked` and a note on why it's parked |

---

## Step 4: Enrich

For each classified item:

1. Add full frontmatter schema (see `CLAUDE.md` for schema)
2. Set provenance fields: `spawned_from:` pointing to original inbox file
3. If external URL present: fetch the content, summarize, append as a section
4. Suggest minimum 3 `[[wikilinks]]` to existing notes
5. Check `Tags/Glossary.md` — tag from glossary, log any new tags before saving

---

## Step 5: Fire vault-log Events (BATCH)

After classifying and enriching all notes, fire all events in a single batch write to `OS/Event_Log.md`:

For each note classified:
```
/vault-log NOTE_CLASSIFIED "[source]" "[destination]"
```

For each new idea note created:
```
/vault-log IDEA_SEEDED "[[Idea_Title]]"
```

For each new tag added to Glossary.md:
```
/vault-log TAG_ADDED "#[tag] → [category]"
```

**Batch format** — write all lines in one append to `OS/Event_Log.md`:
```
YYYY-MM-DD HH:MM | NOTE_CLASSIFIED | Inbox/raw_note.md → Ideas/New_Idea.md | vault-process
YYYY-MM-DD HH:MM | IDEA_SEEDED | [[New_Idea]] | vault-process
YYYY-MM-DD HH:MM | NOTE_CLASSIFIED | Inbox/raw_tool.md → Vault/Tools/Tool.md | vault-process
```

One write. Never N separate writes for N events.

---

## Step 6: Build Output Files

After processing all notes:

1. **Log file:** `OS/Processing_Log_YYYY-MM-DD.md`
   - One row per item: source file → classification → destination → new tags introduced
   - Status flags: ✅ KNOWN / 🆕 NEW / 🤔 Uncertain

2. **Update `CHANGELOG.md`** — one entry per new file created or modified

3. **Update `OS/Sessions/Sessions_Log.md`** with a brief processing summary

---

## Step 7: Move Processed Files

After user approves the output:
Move each processed source file from `Inbox/Random_Notes/` to `Inbox/Random_Notes/Archive/`.
Update `graduated_to:` field in the archived file pointing to its destination note.

---

## Step 8: Integration Pass (MANDATORY — NEVER SKIP)

Run `/integrate-knowledge` after processing.

This is not optional. See the integrate-knowledge skill for the 4-question pass.

---

## Rigor Checklist

Before reporting complete:
- [ ] Every file in Random_Notes/ addressed (classified or explicitly parked with reason)
- [ ] External URLs fetched (no placeholders)
- [ ] Every new note has minimum 3 wikilinks
- [ ] Tags checked against Glossary.md — no orphan tags invented
- [ ] Provenance chain intact (`spawned_from` set on all destination notes)
- [ ] Processing log written
- [ ] CHANGELOG updated
- [ ] `/integrate-knowledge` run
