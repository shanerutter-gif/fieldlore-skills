# Registry publishing — the Official MCP Registry and the Glama claim

Reference for SKILL.md Phases 5–6. Everything below is the exact sequence run for Fieldlore on Dec 11 2026. Statuses verified that day — re-verify before relying.

## 1. Official MCP Registry — the canonical feed

Other registries sync from this one; PulseMCP has stated it will auto-import from it when its submissions reopen. Publish here first.

### The verification file

Generate an Ed25519 keypair. Serve the public half at `https://<domain>/.well-known/mcp-registry-auth`, content exactly one line:

```text
v=MCPv1; k=ed25519; p=<base64 public key>
```

The private key is a local file with `chmod 600`. It is never committed, never pasted into a form, never shared. Lose it and you re-key; leak it and anyone can publish as your domain.

### The publish sequence

```bash
# mcp-publisher: from the modelcontextprotocol/registry GitHub releases
mcp-publisher login http --domain <domain> --private-key <keyfile>
mcp-publisher publish server.json
```

### The server.json Fieldlore shipped (exact)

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

Field notes: `name` is **reverse-DNS** — your domain backwards, then the server name (`io.fieldlore/fieldlore`). `description` is **capped at 100 characters** — write it to fit, don't let the registry truncate it. `remotes[].type` is `streamable-http` for a hosted endpoint.

### The gotcha: "timestamp outside valid window (±15 seconds)"

The first `login http` attempt failed with exactly that error. It was **not** clock skew (the VM clock measured ~1s off) and **not** the key: the registry's verification fetch of the `.well-known` file was slow on a cold first hit, and the signed timestamp aged out before the fetch completed. The immediate retry succeeded (~1.2s). Rule: **on this error, retry before debugging anything** — check your clock once, then retry, then investigate.

### Verify, and keep it true

- Query the registry API for your server name; confirm exactly your entry with your remote URL. Fieldlore verified live as `io.fieldlore/fieldlore` v1.0.0 → `https://fieldlore.io/api/mcp`.
- **The `.well-known/mcp-registry-auth` file must stay deployed permanently.** It is not a one-time proof; it is load-bearing for ongoing verification. Deleting it un-verifies you. Put it on the list of files a redesign is never allowed to drop.

## 2. Glama — submit, then claim

Listing (Fieldlore's): `https://glama.ai/mcp/connectors/io.fieldlore/fieldlore` — Transport: Streamable HTTP.

### Submit

1. Use the **"Hosted endpoint"** tab: name + your MCP endpoint URL. Link a public repo mirror in the description if you have one.
2. The flow requires a **GitHub OAuth Authorize**. The Authorize button **stayed disabled for the automated browser session** — the human taps it in person on their own device/browser, and the submission then completes. This is a 30-second human step; budget for it instead of looping.
3. Approval arrived by **email within minutes**. It landed in the founder's **personal Gmail**, not the business inbox — check both before concluding nothing arrived.

### Claim ownership (HTTP file)

Serve this at `https://<domain>/.well-known/glama.json`, substituting the token Glama issues your account (placeholder shape shown — never copy anyone else's token):

```json
{ "$schema": "https://glama.ai/mcp/schemas/connector.json", "claim": "glama_claim_<your-token>" }
```

Then click **"Check HTTP file"** in the claim dialog. Fieldlore's passed on the first check; the listing then shows **"Ownership verified — You can now manage this listing"** with an Admin tab.

### Properties of the claim

- **Domain-level:** one file covers every connector served from that domain. No DNS record needed.
- **Re-verified:** Glama checks the file again over time — **keep `glama.json` deployed permanently**, same rule as the registry auth file.
- **What claimed buys:** description/thumbnail control, health checks on the endpoint, and surfacing in Glama search. An unclaimed listing exists; a claimed one is yours.

## 3. The two permanent files

Both verification files live under `/.well-known/` and both are infrastructure, not setup debris:

| File | Proves | To whom | If deleted |
|---|---|---|---|
| `mcp-registry-auth` | Domain control for registry publishing | Official MCP Registry | You un-verify; publishing identity breaks |
| `glama.json` | Listing ownership | Glama | Ownership reverts; listing unmanageable |

Add both to your deploy checklist and your redesign checklist. Every other step in registry publishing can be redone; these two must simply never go away.
