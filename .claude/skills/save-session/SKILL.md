# Save Session Skill

> Saves session state to a handoff file and session log. Preserves what was done, what's blocked, and what's next — so the next session starts immediately, not from scratch.

---

## Trigger

User types `/save-session` or session is ending.

---

## Step 1: Determine Mode

Ask: "Is this a new session save or continuing an existing one?"

- **New:** Create fresh session file
- **Continue:** Append to existing session file (never create duplicate)

If user says "continue", "pick up", or "resume" → CONTINUE mode.

---

## Step 2: Collect Session State

Ask the user (or infer from conversation if clear):

1. What was the main thing you worked on today?
2. What got done? (list)
3. What's blocked or pending? (list)
4. Any key decisions made?
5. What should the next session start with?

---

## Step 3: Update `Inbox/_OS — Session Handoff.md`

Append a new session entry at the bottom:

```markdown
---

## Session Log Entry (YYYY-MM-DD HH:MM)

**Channel:** [tool/context]
**What was directed:** [1 line]

**What was built:**
- [bullet]
- [bullet]

**Key decisions:**
- [decision]

**Blocked:**
- [stuck point or N/A]

**Open threads:**
- [ ] [task]
- [ ] [task]

---
*Session updated: YYYY-MM-DDTHH:MM:00*
```

---

## Step 4: Append to `OS/Sessions/Sessions_Log.md`

Format:

```markdown
## YYYY-MM-DD — [Session Title]

**What was directed (strategy):** [1 line]
**What was built (execution):**
- [bullet]

**Key decisions:** [chosen paths]
**Blocked:** [stuck point or none]
**Ownership:** #agent (autonomous) / #user (decision needed) / #joint
**Open threads:** [what needs input next]
```

---

## Step 5: Update `CHANGELOG.md`

If any vault files were created or modified this session, add an entry:

```markdown
## YYYY-MM-DD
- [Created/Updated] `[file path]` — [one-line description]
```

---

## Step 5.5: Fire vault-log SESSION_SAVED

After updating Sessions_Log.md and before confirming, fire the SESSION_SAVED event:

```
/vault-log SESSION_SAVED "[session_id]" "[session title]"
```

This triggers:
1. `OS/Sessions/_Index.md` — add row for this session (or update `continued@HH:MM` on parent)
2. `updated:` date on `Inbox/_OS — Session Handoff.md`
3. Append to `OS/Event_Log.md`: `SESSION_SAVED | [session_id] | [title] | save-session`
4. Append to `CHANGELOG.md` if any vault files were changed this session

---

## Step 6: Confirm

Tell the user:

> Session saved. Next session, start by reading `Inbox/_OS — Session Handoff.md` to pick up exactly here.
>
> **What's pending:**
> [list the open threads]

---

## DO NOT

- Create a new file when continuing an existing session — append only
- Save generic summaries — be specific about files modified and decisions made
- Skip CHANGELOG if files were changed — that's the audit trail
