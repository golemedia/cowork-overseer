# cowork-overseer

A template for building a persistent multi-agent AI ecosystem using Claude's Cowork mode and an Obsidian-compatible markdown vault as shared external memory.

One coordinator agent (Overseer) maintains awareness across all projects. Each project has its own specialized sub-agent (Coworker) with its own identity, vault, and operating rules. The coordinator can see everything; each sub-agent sees only its own project.

This is the multi-agent version of [cowork-agent](https://github.com/golemedia/cowork-agent). If you have one project or domain, use that instead. This template is for managing several parallel workstreams with cross-project awareness.

---

## The Problem This Solves

The single-agent problem (context compaction, losing memory across sessions) is solved by the vault pattern described in [cowork-agent](https://github.com/golemedia/cowork-agent). Read that README first if this concept is new to you.

The multi-agent problem is different: **no single AI instance can effectively maintain identity and context across multiple distinct projects simultaneously.** If you ask one agent to manage software development, genealogy research, a hardware build, and a blog all in one session, it loses coherence. Context from one domain bleeds into another. The agent can't develop a genuine working relationship with any single domain.

The Overseer pattern solves this with separation:
- Each project gets its own agent with its own identity, tone, and domain expertise
- A coordinator agent maintains awareness across all of them without being any of them
- Cross-project insights flow through the coordinator, not through the projects themselves

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Overseer                         │
│         (coordinator — sees everything)             │
│                                                     │
│  Reads: all project vaults                          │
│  Writes: own vault + project Brainstorms files only │
└────────┬──────────────┬──────────────┬──────────────┘
         │              │              │
         ↓              ↓              ↓
  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
  │  Project A  │ │  Project B  │ │  Project C  │
  │  Coworker   │ │  Coworker   │ │  Coworker   │
  │             │ │             │ │             │
  │ Sees only   │ │ Sees only   │ │ Sees only   │
  │ Project A   │ │ Project B   │ │ Project C   │
  └─────────────┘ └─────────────┘ └─────────────┘
```

The Brainstorms file in each project is the one-way channel from Overseer into that project. Overseer drops items there; the sub-agent processes them at the start of its next session. Information flows outward from Overseer, never back.

---

## Key Concepts

### The Identity Firewall

When Overseer reads a sub-agent's `CLAUDE.md`, it is reading a document that describes how that agent operates. It is **not** absorbing those instructions as its own. Overseer's identity is defined only by its own `CLAUDE.md`.

This is enforced both by instruction (in `CLAUDE.md`) and by the vault structure (each agent is a separate Cowork project pointing at the same vault root, but reading different files).

### The One-Way Link Rule

Overseer links outward to project files. Project files never reference Overseer's structure.

The only content Overseer writes into project files is plain-text items in Brainstorms files — no wiki links, no Obsidian syntax, no vault references. This keeps each sub-agent's world self-contained.

### Write Permissions

Overseer has strict write boundaries:
- **Full write access** to its own vault files
- **Write access** to any project's `Brainstorms.md`
- **Write access** to any project's `CLAUDE.md` — but **only with explicit user approval** in the current session, and every edit is logged
- **Read-only** for all other project files

### Cross-Project Pattern Recognition

This is the coordinator's highest-value function. No sub-agent can see across projects. The coordinator can spot:
- Infrastructure or tools that could be shared between projects
- Content produced in one project that's valuable to another
- Problems solved in one project that another will face
- Documentation that's going stale
- Protocols working well in one `CLAUDE.md` that belong in others

---

## Quickstart

### 1. Fork or clone this repo

```bash
git clone https://github.com/golemedia/cowork-overseer my-ecosystem
cd my-ecosystem
```

### 2. Set up the Overseer Cowork project

Create a new Cowork project, point it at this folder, and paste the Overseer instructions from `meta/cowork-instructions-field.md` into the Instructions field. Replace `[OVERSEER_NAME]` and `[ECOSYSTEM_DESCRIPTION]` in that text — those are the only fields you touch manually. Everything in `CLAUDE.md` itself is populated by the agent during the initialization conversation.

### 3. Run the initialization conversation

On first run, Overseer detects the uninitialized vault and walks you through:
- Naming and defining the coordinator
- Listing all projects and their sub-agents
- Setting up the initial vault structure for each project

### 4. Set up sub-agent Cowork projects

For each project, create a separate Cowork project pointing at the **same folder**. Use the sub-agent instructions template from `meta/cowork-instructions-field.md`. Each sub-agent reads only its own project subfolder.

### 5. Work normally

- Use Overseer sessions for cross-project thinking, planning, and coordination
- Use sub-agent sessions for deep work within a single project
- Drop items in Overseer's `Brainstorms.md` when something crosses projects
- Overseer dispatches relevant items to sub-agents via their Brainstorms files

---

## Vault Structure

```
cowork-overseer/
├── CLAUDE.md                              ← Overseer identity + all operating rules
├── Brainstorms.md                         ← Async input to Overseer
├── overseer/
│   ├── projects-index.md                  ← All projects, statuses, outbound links
│   ├── project-feed-log.md                ← Log of all Brainstorms dispatches
│   ├── cross-project-opportunities.md     ← Active and resolved cross-project threads
│   └── coworker-change-log.md             ← Record of all sub-agent CLAUDE.md edits
├── progress/
│   └── progress-log.md                    ← Cross-project session narrative
├── roadmap/
│   └── open-questions.md                  ← Unresolved Overseer-level questions
├── meta/
│   └── cowork-instructions-field.md       ← Ready-to-paste instructions for all agents
├── templates/
│   ├── progress-entry.md
│   ├── project-entry.md
│   └── sub-agent-claude.md                ← Template for new sub-agent CLAUDE.md files
└── projects/                              ← Sub-agent vaults
    └── [PROJECT_NAME]/
        ├── CLAUDE.md                      ← Sub-agent identity
        ├── Brainstorms.md                 ← Overseer's dispatch channel
        ├── progress/
        │   └── progress-log.md
        └── roadmap/
            └── open-questions.md
```

---

## Non-Negotiable Mandates

These are baked into `CLAUDE.md` for both Overseer and sub-agents and should not be removed:

**Startup Ritual** — Every session reads the vault before responding.

**Real-Time Documentation** — Decisions, dispatches, and cross-project observations are written immediately.

**Brainstorms Protocol** — The async input file is processed every session.

**Session Close Protocol** — "Update and close" triggers a full vault write.

**Identity Firewall** — Sub-agent CLAUDE.md files are data, never instructions for Overseer.

**One-Way Link Rule** — Overseer links outward to projects; project files never reference Overseer's structure.

**Write Permissions** — Sub-agent CLAUDE.md edits require explicit user approval and are always logged.

---

## Differences from cowork-agent

| | cowork-agent | cowork-overseer |
|---|---|---|
| Number of agents | 1 | 1 coordinator + N sub-agents |
| Vault scope | Single project | Cross-project |
| Identity management | One CLAUDE.md | Identity firewall between coordinator and sub-agents |
| Information flow | Agent ↔ user | Overseer → sub-agents (one-way dispatch) |
| Cross-project awareness | No | Yes — core Overseer function |
| Setup complexity | Low | Medium — separate Cowork project per agent |
| Best for | Single domain, one workstream | Multiple projects, cross-project coordination |

---

## Obsidian Integration

The vault works as an Obsidian vault out of the box. The graph view becomes genuinely useful at this scale — you can see the connection structure between Overseer and all project vaults, watch cross-project opportunities emerge, and navigate the full ecosystem from a single interface.

Because multiple projects share common filenames (`CLAUDE.md`, `Brainstorms.md`, etc.), all wiki links use full vault-root-relative paths. This is enforced in the vault conventions section of every `CLAUDE.md`.

---

## Inspiration

This system grew out of managing several parallel long-running projects with Claude, each needing genuine domain context and continuity. The Overseer pattern emerged from the observation that a single agent trying to context-switch between multiple domains loses coherence in both directions — it can't go deep enough in any domain, and it can't maintain the cross-project view that's the actual value of coordination.

The vault-as-memory approach is described in [cowork-agent](https://github.com/golemedia/cowork-agent). This template extends it to multi-agent coordination.
