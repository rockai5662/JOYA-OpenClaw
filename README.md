# JOYA for OpenClaw

Use [JOYA](https://github.com/JoyAgents-AI/JOYA) multi-agent governance on [OpenClaw](https://github.com/openclaw/openclaw) — without breaking any existing OpenClaw functionality.

## What This Does

- Adds JOYA's governance rules (axioms, roles, accountability) to your OpenClaw agents
- Keeps all OpenClaw capabilities intact (memory, heartbeats, group chat, skills, etc.)
- Uses JOYA as a reference library, not a replacement for OpenClaw's file structure

## What This Does NOT Do

- Does NOT replace AGENTS.md, SOUL.md, USER.md, or any workspace files
- Does NOT use JOYA's own startup mechanism (AGENT_INIT.md, Tiered Loading)
- Does NOT change OpenClaw's memory system or session management

## Quick Start

**Step 1:** Make sure OpenClaw is running and you can chat with your agent.

**Step 2:** Tell your agent:

```
Read https://raw.githubusercontent.com/<owner>/joya-openclaw/main/SETUP_INSTANCE.md and follow the instructions.
```

That's it. Your agent will clone JOYA, run a setup wizard, and inject governance rules into your workspace.

## Architecture

```
~/.openclaw/workspace/          ← OpenClaw (unchanged)
  AGENTS.md                     ← Original content + JOYA governance block injected
  SOUL.md                       ← Unchanged
  USER.md                       ← Unchanged (+ JOYA Principal reference)
  IDENTITY.md                   ← Unchanged (+ JOYA role)
  MEMORY.md                     ← Unchanged, stays in OpenClaw
  ...

~/joya/
  lib/                          ← JOYA framework (git clone, read-only)
  my/                           ← Instance data (shared across agents/machines)
    agents/ROSTER.md            ← Team roster
    shared/core/                ← Preferences, Principal, Playbook, Infrastructure
    shared/projects/            ← Project registry
    shared/knowledge/           ← Team knowledge base
    shared/tasks/               ← Tasks
    ...
```

## Multi-Machine Deployment

1. Clone JOYA framework on each machine: `git clone https://github.com/JoyAgents-AI/JOYA.git ~/joya/lib`
2. Sync `~/joya/my/` across machines (Syncthing, NFS, or similar)
3. Run `SETUP_INSTANCE.md` on each machine's agent
4. All agents share the same `~/joya/my/shared/` for team coordination

## License

MIT
