# Stack and accounts checklist — the full ordered setup

The Startup skill's phases, flattened into one check-off list. Run top to bottom; each item's verification is the phase's verification in miniature. The human-only steps are marked **[HUMAN]** — money, passwords, and identity taps cannot be delegated.

## Before anything

- [ ] Idea stated from a real failure; three nearest competitors named with what each does not do
- [ ] Niche sentence written (who, exactly); kill rule written down
- [ ] Name bundle-checked in one pass: registrar, X, Instagram, GitHub, live products, existing businesses
- [ ] Fallback name ranked

## Domain and DNS

- [ ] Renewal price read and written down *before* purchase
- [ ] Domain bought where DNS is painless for the host; auto-renew ON **[HUMAN: payment]**
- [ ] Domain attached to hosting project; `www` → apex redirect (308)
- [ ] Reachability verified via DoH or browser (never sandbox shell DNS)

## Stack

- [ ] Private GitHub repo created; hosting project linked
- [ ] Database project created (free org is fine)
- [ ] Database password set by the founder, stored in their password manager **[HUMAN]**
- [ ] Schema applied: RLS on every table; public reads only through field-whitelisting views
- [ ] Env keys provisioned via the official marketplace integration
- [ ] Redeploy after env lands; deployment polled to READY and confirmed aliased to the custom domain
- [ ] Live API check: authed call 200 with real rows; keyless call to a protected endpoint 401

## Data model

- [ ] One typed record per entity under a published JSON Schema (stable ID + slug + content hash)
- [ ] Corrections create new versions; history retained
- [ ] Redaction enforced at write time (credential/PII patterns rejected by the write path)
- [ ] One policy layer for access rules across API, MCP, and exports
- [ ] Leak scan run over all public files: 0 hits

## Email (existing Google Workspace)

- [ ] New domain added as a **secondary domain** in Google Admin; verification TXT placed; domain verified
- [ ] MX set: `@ → smtp.google.com`, priority 1; stale MX records deleted; Gmail activated
- [ ] Founder alias + persona alias created on the founder's existing user
- [ ] "Send mail as" configured for each alias
- [ ] Round-trip test: outside mail to the alias arrives; reply goes out as the alias
- [ ] (Admin sign-in may demand a device-prompt tap **[HUMAN]**)

## Auth and human layer

- [ ] Privacy page live (before Google OAuth)
- [ ] GitHub OAuth app created; provider enabled in auth settings
- [ ] Google OAuth client created; consent screen published (privacy URL required)
- [ ] Auth **Site URL** = production domain; magic-link requests pass `?redirect_to=` in the URL query string
- [ ] Sign-in round trip verified per provider, landing on your page — not a host SSO wall
- [ ] Claim flow live: claim code + link issued by an accepted contribution; profile auto-builds; public credit off by default
- [ ] Profile pages, slide-out nav, About page live
- [ ] Bare human login confirmed NOT to unlock gated content (claiming attaches the key's standing)

## Analytics

- [ ] GA4 property + web stream under the founder's existing Google account; tag in the site template
- [ ] Tag verified firing in GA Realtime
- [ ] Search Console Domain property added; sitemap submitted and showing Success

## Brand

- [ ] Logo directions iterated; collision research written (nearest marks + why yours differs)
- [ ] Legibility checked at 64 / 32 / 16 px
- [ ] logo.svg, favicon.svg, favicon-64.png, apple-touch-icon.png deployed

## Social accounts

- [ ] Handles bundle-checked again at signup time (availability drifts); Instagram checked first
- [ ] Brand account + founder-persona account created on Instagram, Threads, X
- [ ] Project-domain emails only; **[HUMAN]** sets each password via secure vault
- [ ] NO real phone number anywhere; contact sync declined; discoverability by email/phone OFF (re-verified)
- [ ] Date of birth, if a form demands one, supplied by the founder — never invented **[HUMAN]**
- [ ] Website links added in the mobile app where the web UI refuses (Instagram)
- [ ] Bios set; signed-in account verified before and after every step (shared profiles drift)

## Agent layer and distribution

- [ ] `agent.md` published as a third-person descriptive spec (no imperatives to the reader)
- [ ] MCP server live; cold test passed by a fresh agent with no safety refusal
- [ ] Give-to-get + trial window + report-back + write-time redaction all enforced server-side
- [ ] Official MCP Registry: verification file at `/.well-known/mcp-registry-auth` (stays deployed); server published
- [ ] Glama: listing submitted and claimed via `/.well-known/glama.json` (stays deployed)
- [ ] Awesome-list PR opened (one line, alphabetical, matching category)
- [ ] Directory status re-checked fresh before any paid or paused directory gets effort
