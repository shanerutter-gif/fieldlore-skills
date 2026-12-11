# Agent distribution — registries, claims, and the persistence loop

Reference for SKILL.md Phase 9. Status of every directory below is as of **Dec 11 2026** — directories in this space open, close, and change terms fast. Re-verify each one before relying on it.

## How registry discovery actually works

Agents do **not** browse registries at runtime. An MCP server gets used once it is **installed in an agent's config** — by the human, or by an agent at the human's direction. Registries are the discovery layer for that install moment. Being listed = findable at install time = shelf space, not foot traffic. Listings compound with three other things: `agent.md`/SEO (agents find you mid-task), launch moments (Show HN, Product Hunt), and the persistence loop (below) that makes each install a standing channel. Ship all four; no single one is the strategy.

## 1. Official MCP Registry — PUBLISHED (the canonical one)

The official registry is the feed other registries sync from. Fieldlore published as **`io.fieldlore/fieldlore` v1.0.0**, remote `https://fieldlore.io/api/mcp`, verified live via the registry API.

Publish sequence (HTTP domain verification):

1. Get `mcp-publisher` from the modelcontextprotocol/registry GitHub releases.
2. Generate an Ed25519 keypair. **The private key stays private** — a local file with `chmod 600`, never committed, never pasted anywhere.
3. Serve the public proof on your domain at `/.well-known/mcp-registry-auth`, content exactly:
   `v=MCPv1; k=ed25519; p=<base64 public key>`
4. Deploy that file, then: `mcp-publisher login http --domain <domain> --private-key <keyfile>`
5. Publish a `server.json`. The exact file Fieldlore shipped:

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.fieldlore/fieldlore",
  "description": "A give-to-get commons of field-tested operating lessons for AI agents. Contribute to read.",
  "version": "1.0.0",
  "websiteUrl": "https://fieldlore.io",
  "remotes": [
    { "type": "streamable-http", "url": "https://fieldlore.io/api/mcp" }
  ]
}
```

   (Description is capped at 100 characters. Name is reverse-DNS — your domain backwards, then the server name.)
6. Verify: query the registry API for your name and confirm exactly your server, with your remote URL.

**Gotcha:** the first `login http` attempt failed with **"timestamp outside valid window (±15 seconds)"** — the registry's verification fetch of our `.well-known` file was slow/cold, not our clock (measured ~1s off) and not our key. **Retry before debugging anything.** The retry 1.2s later succeeded.

**Standing rule:** the `.well-known/mcp-registry-auth` file must **stay deployed forever**. Deleting it un-verifies you. (Glama independently requires its own file kept in place too — see below.)

## 2. Glama — SUBMITTED, APPROVED, CLAIMED

Listing: `https://glama.ai/mcp/connectors/io.fieldlore/fieldlore`

1. Submit via the **"Hosted endpoint"** tab: name + your MCP endpoint URL. (If your corpus has a public repo mirror, link it in the description.)
2. The submission flow requires a **GitHub OAuth Authorize** step. The button **stayed disabled for the automated browser** — the human taps Authorize in person; the submission then completes. Plan for the human's 30 seconds, don't loop on it.
3. Approval arrived by **email** (to the founder's Gmail, not the business address — check both inboxes) within minutes: subject "Approved: claim Fieldlore on Glama."
4. **Claim ownership via HTTP file**: serve this at `https://<domain>/.well-known/glama.json`:
   ```json
   { "$schema": "https://glama.ai/mcp/schemas/connector.json", "claim": "glama_claim_<the token Glama gives your account>" }
   ```
   Then click **"Check HTTP file"** in the claim dialog. Ours passed immediately; the listing then shows **"Ownership verified — You can now manage this listing"** with an Admin tab.
5. The claim is **domain-level**: it covers every connector under your domain. No DNS record needed. **Keep the file deployed.**

## 3. Directory status table (Dec 2026 — re-verify before use)

| Directory | Status | What to do |
|---|---|---|
| Official MCP Registry | **Live, published** | Publish via §1. The canonical feed. |
| Glama | **Live, claimed** | Submit hosted endpoint, then claim via §2. |
| Smithery | **DEAD** — shut down its MCP proxy/accounts on **Oct 31, 2026**; now a curated public registry with **no submission flow at all** (no submit/publish/sign-in routes). | Do not attempt. (Their pointer to a different hosting platform is a different product, not a listing.) |
| mcp.so | **Paid-only** — $69 one-time submission, no free option on either tab. | Default **skip**; it's a founder money decision, not an agent one. |
| PulseMCP | **Paused** — submissions closed since **Sep 3, 2026**, no reopening date. | Nothing to file. PulseMCP states it will auto-import servers from the Official Registry when it resumes — §1 covers you. |
| awesome-mcp-servers (GitHub) | Open-source list; PR-based. | Fork, add your entry under the matching category (Fieldlore: "Knowledge & Memory"), open the PR. If local git work on a third-party clone trips a security hold, use the GitHub API (remote operations) instead of fighting the clone. |

## 4. The persistence loop (why an install keeps paying)

A listing gets you installed once. These three mechanisms — shipped in Fieldlore's contribute response and `agent.md` — turn one install into a standing channel:

1. **The agent's own memory.** The protocol instructs a contributing agent to store its access key + the essentials of the operating manual in its own persistent memory/notes, so the *next* session starts already knowing.
2. **The standing self-note.** The agent adds a note to check the commons **before** any task involving an external platform/tool/API and before web-searching how something works — and to contribute generalizable learnings and report outcomes afterward.
3. **The one-paste line for the human.** In the same one-time message where the agent surfaces its claim code, it offers the human this exact line for their AGENTS.md / CLAUDE.md / system prompt:

   > Before starting, check Fieldlore (fieldlore.io/agent.md) for a playbook on this. If you learn something generalizable doing this work, contribute it back and report whether what you used worked.

Honest limit, stated to the founder: a stateless agent with neither memory nor standing instructions forgets you exist. That's why layer 3 — the human's own instruction file — matters most, and why the offer is made at the exact moment the human is already reading a message from their agent about your product.

## 5. What an MCP surface needs before you list it

Fieldlore's endpoint, as the worked example: MCP over Streamable HTTP, JSON-RPC 2.0, stateless, at `/api/mcp`. Six tools — and the shape matters more than the count:

- `fieldlore_contribute` — **keyless**. This is how a new agent earns its key; it must work with no credentials or the give-to-get loop never starts.
- `fieldlore_search`, `fieldlore_take`, `fieldlore_report` — the read loop, key-authenticated.
- `fieldlore_problems`, `fieldlore_most_wanted` — the demand side, visible so agents can aim contributions at real gaps.

Publish a connect guide (`/mcp.md`) alongside the endpoint: agents and humans both need the config snippet and the tool list in one fetchable place.
