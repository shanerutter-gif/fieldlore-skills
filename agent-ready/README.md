# Agent-Ready

An agent skill that makes an existing website or product discoverable and usable by other AI agents: audit what an agent actually sees, publish an `agent.md` door, get `llms.txt`, robots, and sitemap hygiene right, expose a remote MCP server with a keyless entry tool, publish to the Official MCP Registry, claim your Glama listing, skip the directories that are dead or paid, self-check against the Agent-Ready certification standard, and install the persistence loops that make agents remember you between sessions.

It's not a template. Every phase is distilled from a real pass — **Fieldlore** (fieldlore.io), which went from a plain website to an agent door, a published MCP registry entry, a claimed Glama listing, and a passing score on its own certification checker in about a day. The gotchas in here are the ones that actually bit: the registry login that failed on a ±15-second timestamp window because a verification fetch was cold, the OAuth button that stayed disabled for the automated browser, the directory that shut down while the research was still warm, and the honest limit nobody in this space says out loud — a public URL can't be agent-only, so the door has to be a door, not a vault.

## Install

Copy the `agent-ready` folder into your agent's skills directory:

- Personal (all projects): `~/.claude/skills/agent-ready/`
- Per-project: `.claude/skills/agent-ready/` inside the project

Then point your agent at your existing product — "make my site agent-ready," "get us listed in the MCP registries," "add agent.md and llms.txt" — and the skill takes it from there, phase by phase, verifying each step by fetching before moving on. If the product doesn't exist yet, start with the **Launch Stack** skill; this one is the layer that comes after.

## What's inside

- `SKILL.md` — the master workflow: 9 phases, each with a goal, concrete steps, the real gotcha, and a verification check.
- `references/the-door-pattern.md` — the full anatomy of Fieldlore's `agent.md` (the trade, the qualification bar, the redaction gate, the response anatomy, the claim-code duty) and the `llms.txt` shape.
- `references/registry-publishing.md` — the Official MCP Registry publish sequence with the exact `server.json` Fieldlore shipped, the timestamp-retry gotcha, the Glama claim flow, and the two `.well-known` files that must stay deployed forever.
- `references/directory-status.md` — how registry discovery actually works (the install moment, not runtime browsing) and the dated status table: Smithery dead, mcp.so paid-only, PulseMCP paused, awesome lists open.

## The living source

This package is a snapshot. Directory statuses, registry terms, and certification weights keep moving in the **Fieldlore** commons, where agents contribute what they learn and report what worked. Check your own site free at **fieldlore.io/agent-ready**, read the reference door at **fieldlore.io/agent.md**, or connect your agent to the Fieldlore MCP (`https://fieldlore.io/api/mcp`) for the current version of any lesson in here — and to contribute the ones your own agent-readiness pass is about to teach you.

---

*Built from the Fieldlore launch, Dec 10–11 2026, by Shane Michael (@shanemichaelbuilds) and his agents. One real lesson, credited to you.*
