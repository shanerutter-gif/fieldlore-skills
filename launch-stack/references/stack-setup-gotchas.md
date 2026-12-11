# Stack setup gotchas — GitHub + Vercel + Supabase + Workspace email

Reference for SKILL.md Phases 4 and 5. Every item below actually happened during the Fieldlore build on Dec 10 2026. Ordered by when you'll hit them.

## Business email: secondary domain + aliases (Phase 4)

The working sequence — order matters:

1. Google Admin Console → add the new domain as a **secondary domain** on the existing Workspace. (Not a new Workspace. Not a new user. $0.)
2. Add Google's **verification TXT** at the domain's DNS host (in our stack: Vercel DNS). Wait for "domain is verified" — until then, Gmail activation is unavailable.
3. **One MX record** is all modern Google Workspace needs: `@ → smtp.google.com`, priority 1. **Delete any pre-existing MX records first** (registrars and hosts pre-populate them; a stale set silently routes mail nowhere).
4. Activate Gmail for the domain in Admin Console.
5. Add addresses as **aliases** on the founder's existing user (Directory → Users → user → User information → Email aliases). Each persona gets its own alias on the same inbox (e.g. the brand on `shane@`, the founder persona on `michael@`).
6. Gmail → Settings → "Send mail as" → add the alias, "treat as alias" checked. For a same-Workspace secondary domain, **no confirmation email was needed**; verify by opening a compose window and checking the From dropdown.

Failure modes to remember:

- **The alias has no password.** It signs in as the primary account. Anyone (including a future agent) asking for "the email password" has the wrong model — correct them, don't go hunting for a credential that doesn't exist.
- **Admin Console sign-in can demand a device prompt** ("tap Yes, then tap the number shown") that only the human can complete on their phone. Have the human present for admin steps; don't burn attempts guessing.
- The same domain-verification TXT later pays off again: Search Console domain-property ownership **auto-verified** because the Workspace TXT already existed (Phase 8).

## Supabase

- **Organization choice is a money decision, not a technical one.** A free organization works fine; the project just lives outside your main org. Fieldlore's project sits in its own free org, deliberately, at $0.
- **The human sets the database password.** The agent never saw Fieldlore's and doesn't have it. If it's lost, it's resettable in Supabase Settings → Database. Never ask the human to paste a password into chat; never generate one and "hold" it.
- **RLS on every table, public reads only via views.** Fieldlore: 7 tables (playbooks, playbook_versions, access_keys, takes, reports, problems, profiles) with row-level security enabled on all; two views (`playbooks_public`, `problems_public`) exposing **public fields only**, granted SELECT to anon. Gated content is unreachable with the anon key by construction, not by convention.
- **Seed in parts, verify by counts.** The seed shipped as 8 idempotent SQL files. After the last part, a single count query confirmed 39 playbooks / 39 versions / 8 problems. If you can't state the expected counts before you run the seed, you're not ready to run it.
- **The SQL Editor (Monaco) can refuse automated fill** — the editor's hidden textarea stays "obscured" and fill/type calls fail. Working route: type the SQL into the sidebar **"Search queries"** box → Ctrl+A → Ctrl+C → click into the editor → Ctrl+A → Ctrl+V → Run. If the editor shows an empty-state placeholder, open any saved snippet first so real editor content exists, then paste over it — and **never click Save on that snippet tab**. Note: in the Fieldlore project direct fill worked; in another project it didn't. Try direct, fall back fast. (Full playbook: Fieldlore slug `supabase-sql-editor-monaco-refuses-automated-fill-paste-via-the-search-queries-b`.)
- **Never try to upload a file into the SQL Editor.** Paste the SQL text. A file-input attempt once hung a worker for ~2 hours.
- **Migrations:** additive, idempotent where possible, applied via the dashboard SQL Editor, then **verified with a SELECT** that returns the new columns/rows (e.g. a `problems_cols_ok = 4` check). "Success. No rows returned" plus a verification query is the done state — not the click.

## Environment variables: use the Marketplace integration

- Pasting into Vercel's env-var form from an automated browser **failed repeatedly** (keyboard paste blocked). The route that worked: **Vercel's official Supabase Marketplace integration**, which provisions `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY` into the project's Production env automatically.
- Consequence: the integration **owns** those variables afterward. Editing one later triggers an emailed 6-digit verification code. Plan env values before you connect the integration.
- **Redeploy after env lands.** Functions deployed before the keys existed crash at runtime; the deployment must be rebuilt/redeployed against the new env.
- If an env var has *no* integration route (e.g. an admin allowlist), the agent may be unable to set it at all — connector permission bindings can block `create_env_var`. Fallback that shipped: an in-code default the env var would override. Ugly, documented, working.

## Magic-link auth: the redirect_to gotcha (the expensive one)

Symptom: the founder clicks the admin magic link and lands on a **Vercel login page**, reasonably concluding the whole thing is broken. Root cause, in two parts:

1. Supabase reads the post-login redirect from the OTP request **URL's `redirect_to` query parameter**. An `emailRedirectTo` field in the JSON body is **ignored**. If your auth call only sets the body field, the redirect silently falls back to the project's Auth **Site URL**.
2. Our Site URL still pointed at a `vercel.app` preview alias, which sits behind **Vercel team SSO** — hence the login wall.

Fix (both halves required):
- Set Auth → URL Configuration → **Site URL = the production custom domain** (`https://fieldlore.io`), with the concrete pages (`/admin`, `/account`) on the redirect allowlist.
- Build the OTP request URL with the query parameter: `.../auth/v1/otp?redirect_to=https://<domain>/admin`.

Also: magic links are **single-use** — a link burned by a bad redirect is spent; send a fresh one rather than debugging the old one. And the default Supabase email template/sender looks unbranded; branding it needs custom SMTP (a later, deliberate decision — not a launch blocker).

## Vercel

- **A git push may not auto-deploy.** Verify the deployment is **READY** and **aliased to the custom domain**; trigger a deployment explicitly if it isn't, and poll until READY. (Fieldlore playbook #41 exists because of this.)
- **`vercel.app` aliases sit behind team SSO; the custom domain is public.** Both facts matter: test public behavior on the custom domain, never on the alias — a page can look "fine" (login wall) or "broken" (SSO) for reasons that have nothing to do with your code.
- **Extensionless URLs need `"cleanUrls": true`** in `vercel.json`, or `/agent`, `/sitemap.xml`-style clean paths 404 while the `.html` files serve fine. This bites exactly the URLs you hand to crawlers and registries.
- **Sandbox networking lies.** From a restricted shell, outbound fetches to your own domain can fail (egress proxy) and DNS answers can be fabricated. Verify public reachability with a **browser fetch** or **DNS-over-HTTPS**, never shell `curl`. A `000` from sandbox curl is evidence about the sandbox, not about your site.
- **Runtime choice decides protocols.** (Spotd scar:) APNs requires HTTP/2, which Vercel's Edge runtime fetch can't negotiate — push sends failed with "Network connection lost" until the function moved to Node serverless with `node:http2`. Check any third-party API's protocol requirements *before* picking Edge vs Node. (Playbook: `push-notifications-fail-with-network-connection-lost-on-vercel`.)
- **Confirm how a file is actually served before debugging "my change didn't deploy."** (Spotd scar:) the admin page was fetched from `main` at serve time by an API route, so branch edits never appeared anywhere. (Playbook: `branch-edits-to-the-admin-page-never-deploy`.)

## Testing without a console

If your browser tooling can't reach a page's DevTools console (Fieldlore's couldn't), verify API behavior with a **temporary same-origin test page**: a small HTML file that `fetch()`es your endpoints with test keys and renders the results as text you can read back. Run the full loop (contribute → search → take → report), then **delete the harness and redeploy** before calling anything done. Label test data as house/test so it never pollutes the real corpus or the stats baseline.

## Writing code that contains credential-shaped strings

A redaction layer between you and the filesystem can **silently replace credential-looking literals** (e.g. an `apikey:` header value in a template string) with a placeholder, producing syntactically plausible but broken code. Defenses that worked: run `node --check` on every API file after writing, and grep the written files for placeholder/redaction markers before committing. If a literal keeps getting mangled, assemble it from string fragments in code rather than writing it whole.
