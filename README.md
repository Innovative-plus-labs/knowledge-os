# KiP — Knowledge is Power

> A structured second brain OS for serious practitioners. Built on knowledge management theory. Wired for AI. Designed to compound.

Most note-taking systems are write-only. You capture forever, review never, and wonder why the vault doesn't feel alive.

KiP is different. It's an Obsidian vault with an AI operating system built in — governance files that tell Claude how to behave in every zone, skills that automate the heavy lifting, and a session memory layer that means Claude never starts cold again.

The vault is the memory. Knowledge compounds. Patterns emerge.

---

## The Problem It Solves

Raw capture is cheap. Most professionals have gigabytes of notes that have never been read twice. The knowledge sits, disconnected, and contributes nothing to decisions or output.

KiP implements the full pipeline:

```
Raw Capture → Classification → Enrichment → Ideas → Maps → Projects → Output
```

Nonaka and Takeuchi proved knowledge doesn't compound on its own — it needs a structure that converts raw capture into explicit frameworks, and explicit frameworks back into mastery. Most second brains stop at step one. KiP goes all the way.

---

## What's Inside

### Folder Architecture
Domain-agnostic zones: `Inbox/`, `Ideas/`, `Projects/`, `Content/`, `Research/`, `Portfolio/`, `Maps/`, `Core/`. Each zone has a local governance file (`_OS*.md`) that tells Claude how to behave there. No drift, no hallucination, no generic responses.

### Core OS Layer
`CLAUDE.md` at the vault root loads your identity, voice profile, and positioning at every session. One file. Every session starts in context.

### 6 Skills (install once, use forever)

| Skill | What it does |
|-------|-------------|
| `vault-onboard` | First-run interview → generates your `Core/` identity files |
| `vault-process` | Processes raw `Inbox/` notes → classified, enriched, filed |
| `vault-health` | Weekly diagnostic → surfaces gaps, dead zones, stale notes |
| `save-session` | Saves session state → session log + handoff file |
| `integrate-knowledge` | 4-question synthesis pass → surfaces contradictions and connections |
| `vault-log` | Event dispatcher → logs every state change to the audit trail |

### The Provenance Layer
Every note carries a `spawned_from` / `graduated_to` chain. Every idea is traceable from raw capture to published output. Your knowledge has receipts.

### Session Continuity
Claude doesn't have persistent memory. The vault does. Run `/save-session` before you close. Next session, Claude reads the handoff file and picks up exactly where you left off.

---

## Setup

**Prerequisites:**
- [Obsidian](https://obsidian.md) (free)
- [Claude Code](https://claude.ai/code) CLI

**Install:**

```bash
git clone https://github.com/innovation-plus-labs/kip.git my-vault
cd my-vault
claude
```

Then type `/vault-onboard`. The onboarding interview (10-15 minutes) generates:

- `Core/voice.md` — your writing voice
- `Core/about-me.md` — your identity, audience, pillars
- `Core/positioning.md` — your positioning and what you're building
- `Core/decisions.md` — the "already decided" log that stops circular thinking

After that, the vault knows who you are. Every session uses that context.

---

## Three Starter Personas

Pick the one that fits during `/vault-onboard`:

**Creator** — Content creator building an audience. Tags, hooks, content pipeline, 10-category video system.

**Consultant / Operator** — Business professional managing clients, projects, and proprietary frameworks. Diagnostics, case studies, IP capture.

**Researcher** — Academic or deep-work practitioner. SLR support, literature review, PRISMA workflow, citation provenance.

You can switch or combine personas at any time.

---

## What Makes This Different

**1. The OS layer is mandatory, not optional.**
Governance files live inside each folder and define Claude's behavior in that zone. The vault is self-enforcing.

**2. Skills live next to your vault.**
They're in `.claude/skills/`. They're yours to modify, extend, and version-control. No external dependency.

**3. The vault reviews itself.**
`/vault-health` runs a weekly diagnostic — dead zones, stale notes, fragmented tags, ideas that never got enriched. You get a gap report, not silence.

**4. Every idea has a receipt.**
Provenance is non-negotiable. Click any output and trace it to the raw capture that created it. Makes the system demo-able to clients.

**5. Claude reads, not remembers.**
Session context doesn't persist — the vault does. The session memory architecture means you never re-explain yourself.

---

## The Enterprise Layer

KiP is the minimal free version of a full Knowledge Management install.

For organizations that need the complete stack — onboarding protocol, team vault architecture, custom skill development, Innovation Funnel integration, and hands-on install — see [Innovation+ by Dr. Aziz](https://innovationplus.sa).

---

## Contributing

Built in public. Issues, PRs, and persona configs welcome.

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT. Fork it, modify it, build on it. Attribution appreciated, not required.
