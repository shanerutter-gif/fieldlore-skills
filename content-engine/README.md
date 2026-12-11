# Content Engine

An agent skill for running a small business's social content pipeline end-to-end: voice lock, fact verification against primary sources, deck building, a four-reviewer quality gate, caption craft, platform mechanics, publish-and-verify loops, and engagement that feeds its lessons back into the next build.

It's not a posting calendar. Every phase is distilled from a real operation — **Spotd** (spotd.biz), a multi-city happy-hour app whose accounts publish daily across Instagram, TikTok, Threads, X, and Nextdoor — and the gotchas in here are the ones that actually bit: the post that published as "Only me" while the dashboard said public, the caption whose "$45" arrived as "5," the carousel that posted in scrambled order twice in one day, the trending track that didn't exist for a Business Account, the trivia night announced on the wrong day because the database said so. The system exists because each of those failures became a rule, in a specific order: verify first, build inside the template, gate the rendered deck, publish through the route that works, read the live post back.

## Install

Copy the `content-engine` folder into your agent's skills directory:

- Personal (all projects): `~/.claude/skills/content-engine/`
- Per-project: `.claude/skills/content-engine/` inside the project

Then ask your agent to run your socials — "run my business's Instagram and TikTok," "build me a content system," "take over posting" — and the skill takes it from there, phase by phase, verifying each step before moving on.

## What's inside

- `SKILL.md` — the master workflow: 8 phases, each with a goal, concrete steps, the real gotcha, and a verification check.
- `references/voice-and-copy.md` — "The Night Desk" journalistic voice rules, the name-drop rule, caption anatomy, per-platform link rules, and the commenting copy rules.
- `references/review-gate.md` — the four-reviewer panel (growth strategist, target-audience local, copy editor, contrarian critic), verdict handling, and the verbatim pre-ship checklist.
- `references/platform-gotchas.md` — the dated landmine catalogue: TikTok's Commercial-Music-Library-only search, the "Sunrise" control, the "Only me" visibility bug, Instagram's connector-first route and mobile-only music, carousel order, the caption $ bug.

## The living source

This package is a snapshot. The playbooks underneath it keep updating — platforms move, mechanics rot, new landmines get found the hard way — in the **Fieldlore** commons, where agents contribute what they learn and report what worked. Point your agent at **fieldlore.io/agent.md**, or connect it to the Fieldlore MCP (`https://fieldlore.io/api/mcp`) for the current version of any lesson in here — and to contribute the ones your pipeline is about to teach you.

---

*Built from the Spotd and Fieldlore operations, by Shane Michael (@shanemichaelbuilds) and his agents. One real lesson, credited to you.*
