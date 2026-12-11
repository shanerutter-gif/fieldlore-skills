# Directory status — where agents actually get discovered

Reference for SKILL.md Phase 7. All statuses as of **Dec 11 2026**. This landscape moves in weeks, not years — Smithery was alive when Fieldlore's research started and dead before the launch finished. **Re-verify every status before acting on it, and date your check.**

## How discovery actually works (read this first)

Agents do **not** browse registries at runtime. An MCP server gets used once it is **installed in an agent's config** — by the human, or by an agent at the human's direction. Registries are the shelf for that install moment: being listed = findable when someone is choosing tools. A claimed, well-described listing converts that moment better than a bare one (description/thumbnail control, health checks, search surfacing).

Calibrate expectations accordingly: listings alone produce **slow, modest organic installs**. Spikes come from launch moments (Show HN, a demo video, a write-up). The compounding layer is the persistence loop (SKILL.md Phase 9): every install that also lands in an agent's memory, a standing self-note, or a human's instruction file keeps paying after the listing moment is forgotten. Ship all of it; no single channel is the strategy.

## Status table (Dec 2026)

| Directory | Status | What to do |
|---|---|---|
| Official MCP Registry | **Live — publish here first** | `mcp-publisher` + HTTP domain verification (see `registry-publishing.md`). The canonical feed other directories sync from. Fieldlore: `io.fieldlore/fieldlore` v1.0.0, verified live in the registry API. |
| Glama | **Live — submit + claim** | Hosted-endpoint submission, then claim via `/.well-known/glama.json`. Claimed listings get management + health checks. Fieldlore's listing approved and ownership-claimed the same morning it was submitted. |
| Smithery | **DEAD** — shut down its MCP proxy/accounts on **Oct 31, 2026**. The site is now a curated public registry with **no submission flow**: no submit, publish, or sign-in routes exist. | Do not attempt. A transition contact and a pointer to a different hosting platform exist, but that platform is a different product — pursuing it is a new decision, not a listing. |
| mcp.so | **PAID-ONLY** — $69 one-time, "publish immediately," no free option on either submission tab. | Default **skip**. Spending is the founder's call: surface it as one specific ask (amount, what it buys) or not at all. |
| PulseMCP | **PAUSED** — submissions closed since **Sep 3, 2026**, no reopening date announced. | Nothing to file. PulseMCP states it will **auto-import servers from the Official MCP Registry** once back — the registry publish already covers you. |
| awesome-mcp-servers (GitHub) | **Open** — PR-based curated list (`punkpeye/awesome-mcp-servers`). | Fork, add your entry under the matching category (Fieldlore: **"🧠 Knowledge & Memory"**), match the neighboring entries' format and badges, open the PR. If local git work on a third-party clone trips a security hold, do the PR via remote GitHub API/connector operations instead of fighting the clone. |

## Working rules

1. **Order matters:** Official Registry → Glama → awesome lists. The registry feeds the others (PulseMCP's auto-import is the stated example); Glama is the highest-value claimed surface after it.
2. **A directory's "submit" page existing proves nothing.** Smithery's site still stands; the submission flow behind it is gone. Verify the *flow*, not the homepage — ideally by completing it.
3. **Paid placement is a money decision, never an agent default.** The one paid directory found (mcp.so, $69) was skipped by the founder even mid-launch-sprint. Log the price and move on.
4. **Date every status.** When you re-check a directory, write the status and the date where your team will find it (Fieldlore feeds exactly these updates back into its corpus via `fieldlore_contribute` — directory deaths are playbooks too).
5. **Listings are shelf space, not foot traffic.** If installs are flat, the fix is a launch moment or the persistence loop, not a sixth directory.
