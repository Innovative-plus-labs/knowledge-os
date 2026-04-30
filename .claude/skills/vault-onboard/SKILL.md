# Vault Onboard Skill

> First-run interview that generates the Core/ identity files for a new knowledge-os vault. Run once, update as you evolve.

---

## When to Run

- First time setting up this vault
- Major identity/positioning shift
- User says `/vault-onboard`

---

## Step 1: Check Existing Files

Before interviewing, check:

```
Core/about-me.md
Core/voice.md
Core/positioning.md
Core/decisions.md
```

If all 4 exist: ask the user "Are you updating your profile or starting fresh?" before proceeding.

If any are missing: proceed with the full interview.

---

## Step 2: Pick a Persona Config

Ask:

> Which persona fits you best right now? (You can mix or switch later.)
>
> **A) Creator** — building a personal brand, audience, and content engine
> **B) Consultant / Operator** — managing clients, projects, frameworks, and IP
> **C) Researcher** — academic or deep-work learner; literature reviews, citations, synthesis
> **D) Custom** — I'll describe my own setup

Record the answer. It adjusts which sections get more depth in the generated files.

---

## Step 3: The Interview

Ask these questions **one at a time**. Wait for the answer before asking the next. Do not batch them.

**Identity**

1. What's your full name and what do you do in one sentence? (Don't filter — rough is fine.)
2. What's the domain you operate in? (e.g., innovation management, real estate, software engineering, education)
3. What's the specific geography or market you care about most? (Could be global, could be a city.)

**Audience**

4. Who are you primarily building for? (Describe the specific person — role, level, pain.)
5. What does that person struggle with most that you can solve?
6. What do you want them to feel or be able to do after working with you?

**What You're Building**

7. What are the 3-5 main topic pillars you cover? (Think: if someone follows you for a year, what do they learn?)
8. What's your core point of view — the contrarian or non-obvious thing you believe about your domain?
9. What are you building right now? (Products, content, ventures, IP — be specific.)

**Voice**

10. Describe how you want to sound in writing. (Formal? Casual? Irreverent? Academic? Give me 3 adjectives.)
11. Who do you sound like — or want to sound like? (Real person, not aspirational fluff.)
12. What's the thing you absolutely never want to say or sound like?
13. Give me one sentence you've written or spoken that felt exactly right — the clearest expression of your voice.

**Decisions Already Made**

14. What's already decided — something you'd never want an AI to bring up again or debate? (e.g., positioning, business model, a relationship you've ended, a tool you've picked.)

**Gaps and Goals**

15. What's the one thing your vault should help you do that you can't currently do well?

---

## Step 4: Generate Core/ Files

After all 15 answers, generate these 4 files:

### `Core/about-me.md`

```yaml
---
type: governance
status: evergreen
domain: [user's domain]
tags: [identity, about-me, os]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Content:
- **Name & Role** (from Q1)
- **Domain** (from Q2-Q3)
- **Primary Audience** (from Q4-Q6)
  - Who they are
  - Their core struggle
  - What success looks like for them
- **Topic Pillars** (from Q7 — list each with 1-line description)
- **Point of View** (from Q8 — the non-obvious belief)
- **What I'm Building Right Now** (from Q9)
- **What Claude Should Never Do** (from Q12, Q14)

### `Core/voice.md`

```yaml
---
type: governance
status: evergreen
domain: [user's domain]
tags: [voice, content-production, os]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Content:
- **Who I Sound Like** (from Q10-Q11 — synthesize into a 3-sentence description)
- **Tone** (from Q10 adjectives — what this voice hits, what it never hits)
- **Sentence Rhythm** (infer from Q13 — short/punchy, longer analytical runs, etc.)
- **Signature Phrases** (from Q13 — any patterns, quotes, framings)
- **Off-Limits** (from Q12 — language, phrases, registers to never use)
- **The Voice Test** (a single sentence the user can use as a test: "Does this sound like [name] talking to [audience] over [context]?")

### `Core/positioning.md`

```yaml
---
type: governance
status: evergreen
domain: [user's domain]
tags: [positioning, strategy, os]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Content:
- **One-Line Position** (synthesized from Q1-Q3, Q8)
- **The Moat** (what combination of credentials/experience/positioning no one else has)
- **Target Audience** (from Q4-Q6, more detailed than about-me)
- **What I'm NOT** (from Q12, Q14 — the anti-positioning)
- **Content/Work Funnel** (if Creator persona: Awareness → Trust → Conversion; adapt for other personas)

### `Core/decisions.md`

```yaml
---
type: governance
status: evergreen
domain: [user's domain]
tags: [decisions, os]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Content:
- **The Already-Decided Log** — table format:
  | Decision | What was decided | Why | Date |
  |----------|-----------------|-----|------|
  | [from Q14] | [choice] | [reason user gave] | [today] |

- **How to Use This File:**
  - Add to it whenever you make a significant decision
  - Claude reads this at session start — decisions here don't get reopened
  - If a decision needs revisiting, write a new row; don't delete the old one

---

## Step 5: Adjust for Persona

**Creator additions** to `Core/about-me.md`:
- Content categories (list their main formats)
- Platform priorities
- Publishing cadence (if known)

**Consultant/Operator additions** to `Core/about-me.md`:
- Service/offering types
- Typical client profile
- Frameworks they rely on most

**Researcher additions** to `Core/about-me.md`:
- Active research area(s)
- Output formats (papers, reports, talks)
- Citation style preference

---

## Step 6: Update Handoff

After generating all 4 files, append to `Inbox/_OS — Session Handoff.md`:

```
## Onboarding Complete — YYYY-MM-DD

Core/ files generated:
- [x] Core/about-me.md
- [x] Core/voice.md
- [x] Core/positioning.md
- [x] Core/decisions.md

Persona selected: [Creator / Consultant / Researcher / Custom]

Next step: Run `/vault-process` when you have raw notes to classify.
```

---

## Step 7: Confirm and Orient

Tell the user:

> Your vault is initialized. Here's what Claude now knows at every session start:
>
> - **Who you are:** [1 sentence from about-me]
> - **Your voice:** [1 sentence from voice.md]
> - **What you're building:** [1 sentence from positioning]
> - **What's already decided:** [N decisions locked in]
>
> When you drop a raw note in `Inbox/Random_Notes/`, run `/vault-process` to classify and enrich it.
> Run `/vault-health` weekly to see what's stale or missing.
> Run `/save-session` at the end of any working session.

---

## DO NOT

- Ask all 15 questions at once — one at a time, wait for answers
- Generate files before the full interview is complete
- Override the user's own phrasing — use their words, don't sanitize
- Invent positioning — only synthesize from what they said
