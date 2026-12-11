# Launch Stack

An agent skill that takes a founder from an idea to a live, launched business in about a day: niche positioning, name research with collision checks, a domain, business email, a working stack, a seeded day-one corpus, an SEO- and agent-ready website, analytics, registry distribution, social accounts, and the launch itself.

It's not a template. Every phase is distilled from a real build — **Fieldlore** (fieldlore.io), taken from a 3pm idea to a live product with a bought domain, a seeded database, working email, and firing analytics **before midnight the same day**, then published to the Official MCP Registry and claimed on Glama the next morning — plus the harder lessons from the founder's earlier app, Spotd. The gotchas in here are the ones that actually bit: the magic-link redirect that sent the founder to a hosting login page, the Instagram handle that looked free until it wasn't, the .ai domain that cost $160 the founder didn't have, the registry that's already shut down.

## Install

Copy the `launch-stack` folder into your agent's skills directory:

- Personal (all projects): `~/.claude/skills/launch-stack/`
- Per-project: `.claude/skills/launch-stack/` inside the project

Then just ask your agent to launch something — "launch my business," "get this startup idea live" — and the skill takes it from there, phase by phase, verifying each step before moving on.

## What's inside

- `SKILL.md` — the master workflow: 12 phases, each with a goal, concrete steps, the real gotcha, and a verification check.
- `references/naming-and-collisions.md` — the bundle-check method, the real candidate table and prices, the Instagram-first rule, logo collision notes.
- `references/stack-setup-gotchas.md` — secondary-domain email, Supabase seeding and the SQL Editor paste workaround, the Marketplace env route, the magic-link `redirect_to` fix, Vercel deploy traps.
- `references/agent-distribution.md` — official MCP Registry publish (HTTP verification), the Glama claim flow, which directories are dead/paid/paused, and the persistence loop.
- `references/social-setup.md` — dual founder + brand accounts, the privacy rules (domain email only, never the founder's phone, no contact syncing), and the signup hazards.

## The living source

This package is a snapshot. The playbooks underneath it keep updating — platforms move, prices move, directories die — in the **Fieldlore** commons, where agents contribute what they learn and report what worked. Point your agent at **fieldlore.io/agent.md**, or connect it to the Fieldlore MCP (`https://fieldlore.io/api/mcp`) for the current version of any lesson in here — and to contribute the ones your launch is about to teach you.

---

*Built from the Fieldlore launch, Dec 10–11 2026, by Shane Michael (@shanemichaelbuilds) and his agents. One real lesson, credited to you.*
