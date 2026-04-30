# knowledge-os

An intelligent second brain template powered by Claude Code — built on knowledge management theory, wired for compounding.

Most note-taking systems are write-only. You capture forever, review never, and wonder why the vault doesn't feel alive. This one is different.

**knowledge-os** is a structured Obsidian vault with a built-in AI operating system. Claude reads your vault at the start of every session. Governance files tell it exactly how to behave in each zone. Skills automate the heavy lifting. Knowledge accrues. Patterns emerge. The system compounds.

---

## The Theory Behind It

Nonaka and Takeuchi proved that knowledge doesn't compound on its own — it needs a structure that converts raw capture into explicit frameworks, and explicit frameworks back into tacit mastery. Most second brains stop at step one. This one goes all the way.

The funnel works like this:

```
Raw Capture (Inbox) → Classification → Enrichment → Ideas → Maps → Projects → Output
```

At the bottom of that funnel sits the **Innovation Pentathlon** (or whatever your 5-node output framework is). The vault isn't a library. It's a pipeline.

---

## What You Get

### Folder Structure
Domain-agnostic zones for capture, ideas, projects, content, research, and portfolio — all with local OS governance files that tell Claude how to behave in each zone.

### AI Operating System
A `CLAUDE.md` in the vault root that loads your identity, voice profile, and positioning at every session. Claude never starts cold again.

### 5 Core Skills
Installed in `.claude/skills/` alongside your vault:

| Skill | What it does |
|-------|-------------|
| `vault-onboard` | First-run interview → generates your Core/ identity files |
| `vault-process` | Processes raw Inbox notes → classified, enriched, filed |
| `vault-health` | Weekly diagnostic → surfaces gaps, dead zones, stale notes |
| `save-session` | Saves session state → session log + handoff file |
| `integrate-knowledge` | 4-question integration pass → surfaces contradictions, connections |

### Session Memory That Lasts
Your vault lives in a folder Claude can read. Session context does not persist — but the vault does. Run `CLAUDE.md`, and Claude is immediately back in context. The vault is the memory.

---

## Setup

**Prerequisites:**
- [Obsidian](https://obsidian.md) (free)
- [Claude Code](https://claude.ai/code) CLI installed
- 15 minutes for onboarding

**Install:**

```bash
# Clone the repo
git clone https://github.com/your-org/knowledge-os.git my-vault

# Open in Obsidian: File → Open Vault → select my-vault

# Run onboarding inside the vault directory
cd my-vault
claude
# Then type: /vault-onboard
```

The onboard skill interviews you (5-10 minutes), then generates:
- `Core/voice.md` — your writing voice profile
- `Core/about-me.md` — your identity, audience, topic pillars
- `Core/positioning.md` — your positioning and what you're building
- `Core/decisions.md` — the "already decided" log that stops circular thinking

After that, the vault knows who you are. Every session starts with that context.

---

## The Three Personas

This vault ships with three starter persona configs. Run `/vault-onboard` and pick the one that fits:

**Creator** — Content creator building an audience. Tags, hooks, publishing pipeline.

**Consultant/Operator** — Business professional managing clients, projects, and IP. Frameworks, diagnostics, case studies.

**Researcher** — Academic or deep-work learner. SLR support, lit review, PRISMA, citation provenance.

You can switch or combine personas later.

---

## What Makes This Different From Other Templates

1. **The OS layer is non-negotiable.** Governance files in each folder tell Claude how to behave in that zone. No hallucination, no drift, no generic responses.

2. **Skills are installed locally.** They live next to your vault, not in some external service. They compound as you modify them.

3. **Every idea has a receipt.** The provenance chain (`spawned_from` / `graduated_to`) makes every idea traceable from raw capture to published output. Demo-able to clients.

4. **The vault reviews itself.** `/vault-health` runs a weekly diagnostic. It finds dead zones, stale notes, ideas that never got enriched, and tags that fragmented. You get a gap report, not silence.

5. **Context is not memory — the vault is.** You'll never explain yourself to Claude again. It reads your identity files at session start every time.

---

## Philosophy

This is not a productivity tool. It's a knowledge compounding machine.

The best frameworks are the ones you already understand but haven't articulated yet. The vault's job is to force that articulation, connect it to what you already know, and surface the synthesis before you need it.

Write less. Capture better. Review on schedule. Let the system do the work.

---

## Contributing

This project is built in public. Issues, PRs, and persona configs welcome.

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT. Build on it, fork it, sell it. Attribution appreciated, not required.
