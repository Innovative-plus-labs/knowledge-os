# Vault Log Skill

> Event dispatcher. Every state change in the vault fires through here.
> One call → correct propagation to all related files, automatically.

---

## Trigger

Called internally by other skills (vault-process, save-session, integrate-knowledge).
Can also be called directly: `/vault-log [event_type] [subject] [destination]`

---

## The Propagation Map

Every event type has a defined list of side effects. When an event fires, ALL side effects run.

---

### TASK_DONE

**Trigger:** A pending task gets completed.

**Side effects:**
1. In `Inbox/_OS — Session Handoff.md`: move task from `- [ ]` to `- [x]` in the relevant section
2. Append to `OS/Event_Log.md`: `YYYY-MM-DD HH:MM | TASK_DONE | [task description] | [triggered_by]`
3. Append to `CHANGELOG.md` if the task involved a file change: `- [Task completed]: [one-line description]`
4. If the task was a project milestone: update `status:` in the project note

---

### TASK_CREATED

**Trigger:** New pending task identified.

**Side effects:**
1. Add `- [ ] [task]` to `Inbox/_OS — Session Handoff.md` under **What's pending**
2. Append to `OS/Event_Log.md`: `TASK_CREATED`
3. If task is part of a project: also add to the project note's task list

---

### NOTE_CLASSIFIED

**Trigger:** Raw note in `Inbox/Random_Notes/` gets classified by `/vault-process`.

**Side effects:**
1. Create destination note with full frontmatter + `spawned_from:` pointing to source
2. Update source note: add `graduated_to: [[destination]]`
3. Move source file to `Inbox/Random_Notes/Archive/`
4. Append to `OS/Event_Log.md`: `NOTE_CLASSIFIED | [source] → [destination]`
5. Append to `CHANGELOG.md`: `- CLASSIFIED: [source] → [destination]`
6. If destination is Ideas/: check if 3+ ideas now share a theme → suggest Map

---

### IDEA_SEEDED / IDEA_GREW / IDEA_EVERGREEN

**Trigger:** Idea status changes.

**Side effects:**
1. Update `status:` frontmatter in the idea note
2. Update `updated:` date in frontmatter
3. Append to `OS/Event_Log.md`: `IDEA_[STATUS] | [[note_title]]`
4. If `IDEA_GREW`: check for Map opportunity (3+ growing ideas with shared theme?)
5. If `IDEA_EVERGREEN`: scan all Maps/ — should this idea appear in any Map?

---

### CONTENT_MOVED

**Trigger:** Content note moves from one pipeline stage to the next.

**Side effects:**
1. Move file to the new stage folder (e.g., `01_Research/` → `02_Scripted/`)
2. Update `status:` and `updated:` in frontmatter
3. Add a stage transition comment at top of note: `> Moved to [stage] — YYYY-MM-DD`
4. Append to `OS/Event_Log.md`: `CONTENT_MOVED | [[note]] | [old_stage] → [new_stage]`
5. If moving to `05_Scheduled/`: trigger Score Gate check (run post-scorer)

---

### CONTENT_POSTED

**Trigger:** Content published (moved to `06_Posted/`).

**Side effects:**
1. Move file to `Content/06_Posted/`
2. Update frontmatter: `status: evergreen`, add `posted_date: YYYY-MM-DD`
3. Add results template to bottom of note (to be filled in 7 days)
4. Append to `OS/Event_Log.md`: `CONTENT_POSTED | [[note]] | [platform]`
5. Append to `CHANGELOG.md`: `- POSTED: [title] on [platform]`
6. Schedule reminder: flag in `Inbox/_OS — Session Handoff.md` — "Add results to [[note]] after 7 days"

---

### CONTENT_RESULTS

**Trigger:** Results added to a posted content note.

**Side effects:**
1. Update the `results` section in the posted note
2. Append to `OS/Event_Log.md`: `CONTENT_RESULTS | [[note]] | [performance summary]`
3. If results are strong (above average): flag the hook/format pattern in a new `Ideas/` note for reuse
4. Update any related content strategy Maps with the performance signal

---

### PROJECT_STARTED

**Trigger:** New project note created in `Projects/`.

**Side effects:**
1. Create project note with full frontmatter
2. Add to `00_Now/Pickup.md` under Active Projects
3. Append to `OS/Event_Log.md`: `PROJECT_STARTED | [[project]]`
4. Append to `CHANGELOG.md`: `- PROJECT STARTED: [name]`

---

### PROJECT_DONE

**Trigger:** Project marked complete.

**Side effects:**
1. Update project note: `status: archived`, add `completed_date: YYYY-MM-DD`
2. Remove from `00_Now/Pickup.md` Active Projects
3. Extract any learnings → create `Ideas/` notes with `spawned_from: [[project]]`
4. Append to `OS/Event_Log.md`: `PROJECT_DONE | [[project]]`
5. Append to `CHANGELOG.md`: `- PROJECT DONE: [name]`

---

### PROJECT_PARKED

**Trigger:** Project moved to Parking Lot.

**Side effects:**
1. Move note to `Parking_Lot/`, update `status: archived`, add `parked_reason:` field
2. Remove from `00_Now/Pickup.md` Active Projects
3. Append to `OS/Event_Log.md`: `PROJECT_PARKED | [[project]] | reason: [reason]`

---

### DECISION_MADE

**Trigger:** Significant decision made.

**Side effects:**
1. Add row to `Core/decisions.md` table: `| [decision] | [choice] | [reason] | [date] |`
2. If decision closes a pending task: fire `TASK_DONE` for that task
3. Append to `OS/Event_Log.md`: `DECISION_MADE | [decision summary]`
4. Append to `CHANGELOG.md`: `- DECISION: [summary]`

---

### ARTIFACT_REGISTERED / ADOPTED / QUARANTINED / DELETED

**Trigger:** Agent artifact status changes.

**Side effects:**
1. Update row in `OS/Agent_Artifacts_Manifest.md` — change `status` column
2. Update `tags:` in the artifact file's frontmatter (add `#adopted` or `#quarantine`)
3. Append to `OS/Event_Log.md`: `ARTIFACT_[STATUS] | [path]`
4. If `ARTIFACT_DELETED`: remove from Manifest (mark `deleted`, don't remove row)

---

### TAG_ADDED

**Trigger:** New tag registered in glossary.

**Side effects:**
1. Add tag to correct category in `Tags/Glossary.md`
2. Append to `OS/Event_Log.md`: `TAG_ADDED | #[tag] → [category]`
3. Update `updated:` date in `Tags/Glossary.md` frontmatter

---

### CORE_UPDATED

**Trigger:** Any file in `Core/` is modified.

**Side effects:**
1. Update `updated:` frontmatter date in the modified file
2. Append to `OS/Event_Log.md`: `CORE_UPDATED | [file] — [what changed]`
3. Append to `CHANGELOG.md`: `- CORE UPDATE: [file] — [summary]`
4. Flag in next session: "Core file changed — verify voice/positioning consistency"

---

### SESSION_SAVED

**Trigger:** `/save-session` completes.

**Side effects:**
1. Append to `OS/Sessions/Sessions_Log.md`
2. Update `OS/Sessions/_Index.md` — add row for this session
3. Update `updated:` date in `Inbox/_OS — Session Handoff.md`
4. Append to `OS/Event_Log.md`: `SESSION_SAVED | [session_id] | [title]`
5. Append to `CHANGELOG.md` if any vault files were changed

---

## How to Call This Skill

Other skills call it like this:

```
/vault-log TASK_DONE "Fix browser-harness Windows ESM" session:2026-04-30_1000
/vault-log NOTE_CLASSIFIED "Inbox/raw_idea.md" "Ideas/New_Framework.md"
/vault-log CONTENT_MOVED "Content/00_Ideas/Video_Hook_Test.md" "02_Scripted"
/vault-log DECISION_MADE "Tasfiyat: pass on this one" "low demand signal, no one suffering yet"
```

Direct user call: `/vault-log [EVENT] [subject] [destination/context]`

---

## Batch Mode

When multiple events fire in one session (common in `/vault-process`), batch the Event_Log appends into one write:

```
2026-04-30 10:05 | NOTE_CLASSIFIED | raw_note_1.md → Ideas/Idea_A.md | vault-process
2026-04-30 10:05 | NOTE_CLASSIFIED | raw_note_2.md → Content/00_Ideas/Video_B.md | vault-process
2026-04-30 10:05 | IDEA_SEEDED | Ideas/Idea_A.md | vault-process
```

One file write. Never N separate writes for N events.

---

## DO NOT

- Skip Event_Log for "minor" changes — everything gets logged
- Duplicate entries — check if the event is already logged before appending
- Fire side effects out of order — the note update happens before the log entry, always
- Update `Core/` files without firing `CORE_UPDATED` — that's the most critical propagation
