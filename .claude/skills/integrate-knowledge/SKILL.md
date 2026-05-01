# Integrate Knowledge Skill

> 4-question integration pass that runs after any significant vault update. Forces synthesis — not just classification. Surfaces what changed, what contradicts, what's now unlocked, and what needs to propagate.

---

## Trigger

- End of every `/vault-process` run (MANDATORY)
- User types `/integrate-knowledge`
- After any significant vault update (3+ notes created or modified)

---

## The 4 Questions

Run these against all notes processed in the current session. Answer each in 2-5 sentences.

---

### Question 1: CHANGE

**"What does this new knowledge change about what I already believed?"**

Look at the new notes and ask: does anything here update, upgrade, or overwrite existing assumptions in `Core/`, `Ideas/`, or `Maps/`?

If yes: flag which existing note should be updated, and how.

If no: state that explicitly — don't pretend there's synthesis where there isn't.

---

### Question 2: CONTRADICT

**"Does any of this contradict something already in the vault?"**

Scan for tension between new content and existing notes.

Contradictions are valuable — they force resolution. Don't smooth them over. Surface them.

If a contradiction is found: present both positions and ask the user to resolve.

If none: state explicitly.

---

### Question 3: UNLOCK

**"What does this knowledge now make possible that wasn't possible before?"**

Think about projects, content, frameworks, and decisions that were blocked or incomplete.

Does the new content give you the missing piece for something?

If yes: flag the project/idea that's now unblocked and suggest the next action.

---

### Question 4: PROPAGATE

**"Where else in the vault should this knowledge land?"**

Identify notes, Maps, or Core/ files that should reference or link to the new content.

Minimum: suggest 3 propagation points (wikilinks to add, sections to update, Maps to extend).

If Core/ files should be updated (positioning, decisions, voice): flag those explicitly and follow the Core edit gate (read `Core/_OS — Core Rules.md` if it exists).

---

## Output Format

Present the 4-question pass in this format:

```markdown
## Integration Pass — YYYY-MM-DD

### CHANGE
[Answer or "No significant changes to prior beliefs."]

### CONTRADICT
[Tension found: [Note A] says X, [Note B] says Y — how do you resolve this?]
OR [No contradictions found.]

### UNLOCK
[Project/idea now unblocked: [link] — suggested next action: [action]]
OR [Nothing newly unlocked.]

### PROPAGATE
- [[Note A]] — add wikilink to [new note]
- [[Note B]] — add reference in section [X]
- [[Maps/[Map]]] — add [new item] to aggregation
```

---

## After the Pass

Append the integration pass to `OS/Sessions/Sessions_Log.md` as a sub-entry under the current session.

Then fire vault-log events for any status changes identified:

- If an idea was updated from seed → growing: `/vault-log IDEA_GREW "[[Idea_Title]]"`
- If an idea reached evergreen status: `/vault-log IDEA_EVERGREEN "[[Idea_Title]]"`
- If a task was closed during synthesis: `/vault-log TASK_DONE "[task description]"`
- If a decision was reached: `/vault-log DECISION_MADE "[summary]" "[reason]"`

Batch these into one append to `OS/Event_Log.md` — same format as vault-process batching.

Ask the user: "Do you want to act on any of these now?"

---

## Verbatim Follow-Up Prompt

After presenting the 4-question pass, always present this exact prompt for the user to use in the next session:

```
Continue from the integration pass in [OS/Sessions/Sessions_Log.md — YYYY-MM-DD entry].
The UNLOCK item is: [summary]. The PROPAGATE items are: [list].
Start by acting on UNLOCK, then PROPAGATE.
```

The user can copy-paste this to start the next session exactly where synthesis left off.
