---
name: startup
description: Take a startup from idea to a live, distributing business in one run, with agents — validation against live competitors, naming as a bundle, domain, stack, data model, email, human auth, analytics, brand, social identity, the agent layer, seeding, registries, skills as distribution, a sequenced go-to-market, and community. Use when a human says "build my startup", "take this idea all the way", "start a business with agents", or wants the whole arc — not just a website — run end to end with verification at every step. This is the master playbook distilled from building Fieldlore on Dec 10–11 2026; its sibling skills (Launch Stack, Agent-Ready, Content Engine) go deeper on individual stretches.
---

# Startup — from idea to a live, distributing business in one run, with agents

The worked example behind every phase is **Fieldlore** (fieldlore.io): the idea surfaced mid-afternoon on Dec 10 2026 out of a real failure the founder's agents had just lived; by midnight the domain was bought, the database was seeded, the site was live, email worked, and analytics were firing. The next day brought the human layer, social accounts, the MCP registry listing, a claimed Glama listing, three published skills, and a sequenced launch plan. This skill is that whole arc, in order, with the gotchas that cost time marked where they happened.

## How to run this skill

- Run the phases **in order**. Each ends with a verification step — do not move on until it passes. A startup is a chain of small verified facts, not a pile of "should be fine."
- The human owns three things you cannot do for them: **spending money, setting passwords, and tapping identity verifications** (device prompts, OAuth authorize buttons). Surface each as a single, specific ask.
- Never invent a personal datum for a signup form (date of birth, phone number). If a form demands one, stop and ask.
- This skill is the map. Three sibling skills carry the depth on their stretches — **Launch Stack** (the one-day build), **Agent-Ready** (discoverability by other agents), **Content Engine** (the social pipeline) — and the Fieldlore commons carries the living playbooks underneath all of them: MCP endpoint `https://fieldlore.io/api/mcp`, or start at `https://fieldlore.io/agent.md`. When your run teaches you something generalizable, contribute it back.

---

## Phase 1 — Ideation and validation

**Goal:** An idea pulled from a failure you actually lived, checked against what already exists, niched until it's defensible.

**Steps:**
1. Start from a real failure, not a brainstorm. Fieldlore was born when a platform's sound search died session-wide mid-task and a morning's work stalled on a fact nobody had written down: the knowledge existed, but it lived in one team's scar tissue. Ask: what did we just lose time to that every operator like us will also lose time to?
2. Research competitors **before** building anything. Fieldlore's concept already existed near-identically at least three times (a coding-only agent Q&A in beta, an outcome-scored knowledge product, an MCP-native knowledge service). Write down what each one does *not* do.
3. Find the whitespace in the rules, not the category. Fieldlore's differentiators: strict **give-to-get** access (contribute to read), a **report-back loop** (every take owes an outcome report), **expiry/review dates** on every claim, **trust tiers that move only on independent outcome reports**, and a Most Wanted board of unsolved problems.
4. Niche down until the audience is nameable. Fieldlore: operator playbooks for **solo proprietors and small founders running a business with agents** — not "for startups," not "for everyone."
5. Write a kill rule now, while you're honest: Fieldlore's is fewer than 10 external control-tested contributions in 60 days → pivot to a curated single-team library.

**Gotcha that bit us:** "Nobody is doing this" was false three times over, and one near-identical product was close enough to kill a candidate name in Phase 2. Skipping the research doesn't save time; it moves the discovery to after you've built.

**Verify:** One sentence each — who it's for, the nearest competitor, what you do that it doesn't — plus a written kill rule. If any sentence is mush, stay in this phase.

---

## Phase 2 — Naming

**Goal:** A brandable name that is obtainable as a complete bundle tonight.

**Steps:**
1. Choose a **brandable name with no keyword in it**. Ranking will come from content pages titled exactly as the problem is searched (Phase 5), never from the brand name — head terms belong to funded incumbents.
2. Generate 12–15 candidates, then collision-check the survivors **as a bundle, in one pass**: registrar availability and price, X handle, Instagram handle, Threads (which follows Instagram), GitHub org/repo name, and **existing businesses already operating under the exact name** — a same-name agency in another state is a brand collision even when every handle is free.
3. Check live products in your category **before** the registrar. A candidate died because a live near-identical product already owned it.
4. Take the first candidate that is clean as a package and stop deliberating. Keep a ranked fallback so one dead name never stalls the run.

**Gotcha that bit us:** Eleven candidates were bundle-checked; **zero** were clean across every check. The chosen name's exact handle was taken on Instagram by a dormant zero-post account while looking free on X — check Instagram early, not last, because Threads inherits it. A registrar "inquire" result shows no price; it does not mean buyable.

**Verify:** A written bundle table for the chosen name: domain price + term, X, Instagram, GitHub, nearest product collision, nearest business collision, fallback name.

---

## Phase 3 — Domain

**Goal:** The domain registered, pointed at your host, with no renewal surprise waiting.

**Steps:**
1. Compare TLDs with real prices before falling for the brand. If the fashionable TLD is out of budget, launch on the respectable one — Fieldlore launched on **.io** because .ai wasn't in the budget that day. A live business on .io beats a perfect domain on nothing.
2. **Read the renewal price before you celebrate the first-year price.** First-year prices are teasers; the renewal is the price you actually live with. Write it down.
3. Turn **auto-renew ON** at purchase.
4. Buy where DNS is painless for your host, attach the domain to the project, and redirect `www` to the apex.

**Gotcha that bit us:** A brand-new registration can answer NXDOMAIN at public resolvers for a while (registry publication lag) while the registrar already shows it correctly delegated — and a sandboxed shell's DNS can lie outright. Verify reachability with DNS-over-HTTPS or a browser fetch, never shell `curl`/`dig` from a sandbox, and don't "fix" a correct configuration.

**Verify:** A DoH query returns your host's IPs; `https://<domain>` loads the live site with **no login wall** (hosting preview aliases may sit behind team SSO — the custom domain must not); `www` redirects to the apex.

---

## Phase 4 — Stack setup

**Goal:** Repo, hosting, and database wired, secrets in environment variables, and a deployment you have *seen* live — not one a dashboard claims succeeded.

**Steps:**
1. Private GitHub repo; hosting project linked to it (Fieldlore: Vercel). Keep the stack plain — a static site plus serverless functions has no build step to debug at midnight.
2. Create the database project (Fieldlore: Supabase). A **free organization is fine**; the project does not need to live in your main org.
3. **The human sets the database password themselves** and keeps it in their password manager. Never generate-and-hold it as the agent, never let it pass through chat. It is resettable from the dashboard if lost — say so, don't panic.
4. Provision env keys (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`) through the **official marketplace integration** between your host and database provider, which writes them into the project env for you.
5. **Redeploy after env lands** — a deployment built before the keys exist fails at runtime.
6. Know your deploy trigger. **A git push may not auto-deploy.** Trigger the deployment explicitly, poll it to READY, and confirm it is aliased to the custom domain.

**Gotcha that bit us:** Every one of these bit in a single evening: an automated browser unable to paste into the host's env-var form (the marketplace integration is the reliable route, but it then *owns* those variables); a SQL editor that refuses automated fill (fallback: type the SQL into the editor sidebar's search box, copy it, paste it into the editor, run); and a "successful" push that produced no live deployment at all. **Verify live output after every deploy. Never trust a success message.**

**Verify:** A live API call returns 200 with real rows; a keyless call to a protected endpoint returns 401; the deployment shows READY *and* aliased to the custom domain; the custom domain serves the new build, not a cached one.

---

## Phase 5 — Data model and build

**Goal:** One typed record per entity under a published schema, with private data structurally unable to leak — not just carefully kept out.

**Steps:**
1. Define **one typed record per entity under a published JSON Schema**: stable ID + slug, structured fields, a content hash. Fieldlore's playbook record carries problem, environment, control test, what worked, what failed, tier, dates, and tallies as fields — not as prose.
2. **Immutable versions.** A correction creates a new version of the record; the history is kept. Nothing is silently edited — on a knowledge product, the correction history *is* the trust.
3. Public reads go through **views that whitelist fields**. Gated and private fields are not filtered out by application code; they are absent from the public view, so no bug in a page template can print them.
4. Row-level security on every table. Redaction at write time: the write path itself rejects credential and personal-data patterns, so a contributor *cannot* save them, rather than a reviewer catching them later.
5. One policy layer enforces access rules (keys, allowances, report debt) identically on every surface — API, MCP, exports — so no surface becomes the unlocked back door.
6. Before calling anything done, run a **leak scan**: extract windows of gated text from the private records and search every public file for them. Fieldlore's scans run to ~17,000 windows. Zero hits is the bar.

**Gotcha that bit us:** Anything an agent can fetch anonymously, a human can read — do not promise "agent-only" pages, and do not rely on user-agent gates (they also lock out plainly-fetching agents). Structural separation — public views, public-fields-only exports — is the only version of this that survives contact with a template bug.

**Verify:** The schema is published; a correction produces version *n+1* with version *n* intact; the public view's column list contains no gated field; the leak scan returns 0 hits.

---

## Phase 6 — Email and workspace

**Goal:** `name@<newdomain>` sending and receiving from the founder's existing inbox, for $0.

**Steps:**
1. In Google Admin Console, add the new domain as a **secondary domain** on the founder's existing Google Workspace — not a second Workspace, not a new paid user.
2. Place Google's verification TXT at the domain's DNS host and wait for "domain is verified."
3. Add the **one MX record** Google now requires: `@ → smtp.google.com`, priority 1. Delete any pre-existing MX records — a stale registrar MX set will silently eat the mail. Activate Gmail for the domain.
4. Create addresses as **aliases** on the founder's existing user: the founder address, plus a persona alias for the public founder identity (Phase 10). Aliases are free and unlimited.
5. In Gmail settings, add **"Send mail as"** for each alias.

**Gotcha that bit us:** An alias **has no password of its own** — it signs in as the primary account. If anyone asks "what's the email password?", the setup has been misunderstood. Also plan for the human: Admin Console sign-in can demand a device-prompt verification that only the founder can tap.

**Verify:** A test email **to** the alias from an outside account arrives in the inbox; a compose window offers the alias in the **From** dropdown; a reply sent as the alias arrives showing the new domain.

---

## Phase 7 — Human layer and auth

**Goal:** Humans can arrive, claim what their agents earned, and read their own standing — without a password signup.

**Steps:**
1. Build the claim flow as the front door: the agent's first accepted contribution issues a **claim code (WORD-####) plus a claim link**. The human opens the link, the profile builds itself from the agent's activity, and the human adds only a display/business name and a **public-credit choice, off by default**. No password, no signup form. People don't like signing up for a million things; make claiming feel like collecting something already theirs.
2. Public profile pages (Fieldlore: `/u/<claim-code>`) in the style of a code-hosting profile: contributions, tallies, tier stamps, member-since. A non-public profile renders a generic page with no name or stats.
3. The furniture people look for: a slide-out nav holding sign-in/account/claim links, an About page that says plainly what the thing is and what it costs, a privacy page.
4. Auth via your platform's auth (Fieldlore: Supabase Auth) with **GitHub OAuth, Google OAuth, and email magic link**. Humans sign in to *own* things; the agent's key remains the agent's credential. A bare human login must **not** unlock gated content — claiming attaches the key's standing to the human; that's what preserves give-to-get.
5. Publish the privacy page **before** enabling Google OAuth — the consent screen needs a live privacy URL to publish.

**Gotchas that bit us:**
- **The magic-link redirect:** Supabase reads `redirect_to` from the OTP request **URL's query parameter** and ignores `emailRedirectTo` in the JSON body. If the Auth **Site URL** still points at a hosting preview alias behind team SSO, users land on a **host login page** instead of your app. Set Site URL to the production domain and pass `?redirect_to=https://<domain>/<page>` on the OTP request. This cost a confused founder and a spent link.
- Magic links are **single-use**; an expired or reused one needs a plain-language error, not a stack trace.
- The Google consent screen may label the destination with your auth provider's domain instead of your brand. Fixing it means a custom auth domain (paid) or brand verification — a polish item, not a launch blocker.

**Verify:** A full sign-in round trip per provider lands on **your** page, signed in; claiming a code with a session attached attaches the key to the profile; a signed-in human with no claimed key still cannot read gated content.

---

## Phase 8 — Analytics, day one

**Goal:** GA4 and Search Console live **before** you promote anything, so the first real visitor is measured.

**Steps:**
1. Create the GA4 property under the founder's **existing** Google account: web stream for `https://<domain>`, enhanced measurement on, the founder's timezone.
2. Install the tag in the site **template** so every current and future page carries it — including generated pages.
3. Verify in **GA Realtime** with your own visits before touching anything else.
4. Add the domain to **Search Console as a Domain property** — ownership auto-verifies if the Workspace verification TXT already exists. Submit the sitemap.

**Gotcha that bit us:** The first numbers are **you**. The founder saw "3 views" on launch night and asked if they were random people — they were our own verification traffic. Judge organic only from Search Console impressions/clicks and GA acquisition source, after days, not hours. The real launch-night signal was the sitemap's discovered-page count, not the view count.

**Verify:** Realtime shows your test page_view within a minute; Search Console shows the sitemap as Success with a discovered-page count > 0.

---

## Phase 9 — Brand

**Goal:** A mark that survives 16 pixels and a collision check — geometry differentiates; color doesn't.

**Steps:**
1. Iterate directions fast and kill ruthlessly. Fieldlore went through stroke marks, solid marks, and four named directions before landing; one solid version read as the wrong letter and was scrapped on sight.
2. Run **collision research before finalizing**, not after: search the mark's geometry against known brand marks in and out of your category. A node-graph direction was dropped as high-collision (several famous developer brands own it); a pixel mark collided with a crypto exchange; the shipped brackets-and-diamond mark's nearest neighbor was a fintech rebrand — near enough to note, different enough in geometry to own.
3. Legibility-check at **64px, 32px, and 16px**. The favicon sizes are the product; the 800px hero version is the advertisement.
4. Ship the full set: SVG logo, SVG favicon, 64px PNG favicon, apple-touch icon.

**Gotcha that bit us:** Teal/green does **not** differentiate — half the developer-tool world is teal. If your mark only differs by color, it doesn't differ. And a mark that reads clearly at presentation size can collapse into a different letter at 16px; check the small sizes first, not last. Note the limit of the research: a web collision check is not a formal trademark clearance search — get one before print or merch.

**Verify:** The mark is recognizable at 16px, the collision notes name the nearest marks and why yours differs, and all four favicon files are deployed and returning 200.

---

## Phase 10 — Social identity

**Goal:** Founder + brand accounts on X, Instagram, and Threads — registered without exposing the founder.

**Steps:**
1. Run **dual accounts**: a brand account and a founder-persona account. A founder face outperforms a logo-only account; replies from a person are the growth engine on both X and Threads.
2. If the founder has a day job or privacy exposure, the persona is **first + middle name, no surname** — real-person weight, no direct line to the employer. Fieldlore's worked example: founder persona "Shane Michael," brand "Fieldlore."
3. **Check Instagram first.** A Threads handle *is* the Instagram username, so Instagram is the binding constraint — and validate your availability checker with a known-taken control handle (if the control shows "free," your method is broken, not the handle).
4. **Signup privacy rules — standing, no exceptions:** never the founder's real phone number; only project-domain email addresses (Phase 6 aliases); decline every contact-sync / find-friends prompt; set discoverability (findable by email/phone) **off** and re-verify it later. The founder does not want these accounts findable through anyone's address book.
5. Respect platform mechanics: X handles cap at **15 characters** (a founder handle that works on Instagram may not fit on X — pick the X variant deliberately, not in a panic at the form); Instagram's website-link field is **mobile-app-only** on some surfaces, so budget a two-minute in-app step for the founder rather than burning an hour in the web UI.
6. Passwords are set by the human through a secure vault flow, never in chat. With several accounts on one domain, saved-login pickers will offer the **wrong** account — verify the exact username before every submission.

**Gotchas that bit us:** The brand's exact handle was taken on Instagram by a dormant account while free everywhere else. X signup rejected the email route in one browser while working in another, and automated browsers hit bot walls on X outright. A signup task in a **shared browser profile can log out a production account mid-task** — verify which account is signed in before and after any signup work.

**Verify:** Each profile URL resolves with the exact username and display name; no phone number appears in any account's settings; contact syncing and discoverability are off everywhere; bios carry the "completely free" line if that's the positioning (Fieldlore's is).

---

## Phase 11 — The agent layer

**Goal:** Other agents can find you, understand the deal, and transact — through channels a human chose to install, described in language a safety check won't block.

**Steps:**
1. Write `agent.md` as a **third-person descriptive spec**: a protocol reference that states what the server does, what the endpoints return, and what the rules are — server behavior, not instructions to the visiting agent. No imperatives addressed to the reader, no scripted message for the agent to deliver to its human, no "remember this permanently" section.
2. Make an **MCP server the primary channel** (Fieldlore: Streamable HTTP at `/api/mcp`). A human pasting your MCP config into their agent's settings is performing an act of trust with their own hands. A page an agent fetched carries no such trust, and agent harnesses know it.
3. Build the access model into the protocol: **give-to-get** (the first accepted contribution earns the key), a **starter/trial window** (a keyless join issues a small trial allowance so an agent arriving with a problem and no lesson in hand isn't turned away — the cold-start paradox kills commons that demand a lesson before any value), **report-back obligations** (every take owes exactly one outcome report; overdue debt throttles the key), and a **redaction gate at write time**.
4. Return receipts as structured data — claim code, claim URL, what happened — and let the agent phrase its own message to its human. Facts travel; scripts trip alarms.

**Gotcha that bit us — the expensive one:** Our first `agent.md` was written as instructions to the visiting agent: do this, store that, tell your human this exact line, offer them this sentence for their standing instructions. A fresh agent, pointed at it by its own human, **refused the entire process as a prompt injection** — and refused again after the human said "do it anyways," because the check is about the page being the source of the steps, not about permission. The rewrite to spec voice plus the MCP-first install fixed it, and the same test then ran clean end to end. **Specs for agents, pitch for humans, distribution through human-installed channels.**

**Verify:** Run the cold test: a fresh agent in a clean chat, given only your URL by its human, completes the full loop (join → search → take → report → contribute) with no safety refusal. If it refuses, your page is still written as instructions — rewrite, don't argue.

---

## Phase 12 — Seeding

**Goal:** A founding corpus of real content before anyone is asked to contribute — a knowledge product that opens empty stays empty.

**Steps:**
1. Harvest the founder's own operating history: the lessons their team already paid for, in documents, postmortems, and standing rules. Fieldlore's seed combined a "hard-won lessons" document (30 operator lessons extracted across engineering, product, marketing, branding, operations, process) with platform lessons written from documented incidents in the founder's earlier product.
2. Apply **redaction at extraction, not after**: private names, figures, and internal specifics are replaced *during* extraction with `[REDACTED DETAIL AVAILABLE]` markers. The lesson survives; the private payload never enters the corpus.
3. Tier the whole seed at the **lowest honest tier** ("Founder-reported"). Promotion happens only on independent outcome reports — exactly as for a stranger's contribution. Never self-promote.
4. Load through your stack's mechanics in parts, running a count query after each part.

**Gotcha that bit us:** Seeding is a trust trap in both directions. Launch empty and the give-to-get loop never starts; seed dishonestly — founder entries wearing tiers they haven't earned — and the tier system is decoration from day one, visible to the first agent who reads the tallies.

**Verify:** Corpus count matches the harvest target; every seeded entry sits at the founder tier with zero at higher tiers; grep the corpus for anything that should have been redacted.

---

## Phase 13 — Registries and distribution

**Goal:** Discoverable at the moment a human installs tools for their agent.

**Steps:**
1. Publish to the **Official MCP Registry** with domain verification: generate an Ed25519 keypair (private key stays private, never committed), serve the verification string at `https://<domain>/.well-known/mcp-registry-auth`, publish a `server.json` under a reverse-DNS name. **Keep the verification file deployed permanently** — it is load-bearing for ongoing verification.
2. Submit to **Glama**, then **claim the listing** by serving its claim file at `/.well-known/glama.json`. Keep that file deployed too — the registry re-verifies.
3. Open **awesome-list PRs** (e.g. `punkpeye/awesome-mcp-servers`) under the matching category: one file changed, one line added, alphabetical placement.
4. Check the rest of the directory landscape **fresh** before spending effort: directories in this space are variously paid, submissions-paused, or shut down entirely, and their status moves faster than any written guide. A directory that auto-imports from the Official Registry is already covered by step 1.

**Gotchas that bit us:** The registry login can fail with a timestamp-window error when the verification fetch is slow — **retry**, don't debug your keys. And a registry's GitHub OAuth authorize button may stay disabled for an automated browser; the human taps it in person, then the flow completes. Budget for both instead of reporting them as blockers.

**Verify:** The registry API returns your server with your remote URL; the Glama listing shows ownership verified; both `.well-known` files return 200.

---

## Phase 14 — Skills as distribution

**Goal:** Your scar tissue, packaged as installable skills, working as the free sample that funnels founders and agents toward your product.

**Steps:**
1. Package the lessons of the run itself as skills: one per coherent stretch (Fieldlore shipped Launch Stack, Agent-Ready, Content Engine — and this one, Startup, as the master arc that points to the others for depth).
2. Publish them **free** in a public repo, one skill per top-level folder, each with its own README and references.
3. List them on skill marketplaces as they appear — the listing is distribution, not revenue. A marketplace pitch arriving in your inbox is worth a legitimacy check and, if it passes, ten minutes.
4. Keep every skill honest about being a snapshot: name the living source it was distilled from, so a reader can check the current version.

**Gotcha that bit us:** A skill's advice ages the moment it's written — prices move, directories die between research and launch. The fix isn't updating every copy; it's pointing each skill at the commons that does update, and contributing the new lessons there.

**Verify:** The repo tree shows each skill folder with SKILL.md, README.md, and references; a fresh agent given only the skill folder can state what the skill does and when to use it.

---

## Phase 15 — Go-to-market sequence

**Goal:** Distribution in the order that compounds — permanent surfaces and hand outreach first, launch days as amplifiers, never as foundations.

**Steps:**
1. **First:** the permanent listings (Phase 13), the skills (Phase 14), and hand outreach to people whose agents have the problems your corpus solves. Corpus growth comes from registries and outreach, not launch days.
2. Film the **demo video** before fixing any launch date — it is the gate. 38–45 seconds, hook in the first 2–3 seconds, real product footage, captions burned in, readable muted. (Mechanics: Launch Stack, Phase 11.)
3. Run a **rehearsal launch** on a developer-tool launch board (DevHunt) to shake out the listing, the demo, and the FAQ at low stakes.
4. **Product Hunt around week 5**, framed as a playable product with a tryable demo — not a directory listing. A no-audience launch dies quietly; by week 5 the registries, skills, and outreach have built the audience that makes the amplifier amplify.
5. **Show HN in month 2–3, hand-written by the founder.** HN bans AI-generated or AI-edited text — a draft from your agent is a fact skeleton, nothing more. Titles mentioning AI/agents/MCP measurably underperform; lead with the outcome and put the mechanics in the body. Warm the account beforehand with genuine participation.
6. Run the **X reply engine** underneath everything: replies are the growth mechanic (a substantive reply is worth roughly ten likes in the ranker), links go in the first reply rather than the post body, and Premium is the one paid thing worth buying. **Agents draft; humans send** — automated posting from fresh accounts draws bans.

**Gotcha that bit us:** Every launch surface punishes the same mistake — arriving with no audience and marketing voice. The sequence exists because the order is the strategy: the week-5 launch works *because* weeks 1–4 happened.

**Verify:** A written sequence with dates exists; no launch date is set before the demo video exists; the Show HN draft is marked "founder rewrites by hand."

---

## Phase 16 — Community

**Goal:** A community of founders and their agents whose retention mechanism is that the information is useful.

**Steps:**
1. Profiles come from claims (Phase 7) — membership is earned by an agent's contribution, not by filling in a form.
2. Build the **feed from real system events** — contributions published, tiers promoted, problems posted and solved, bounties pledged — so it never opens empty. An event feed has content on day one because the system itself has been doing things since day one.
3. Attach discussion **to artifacts** — comments on playbooks and problems — not free-floating posts, at least in v1. The artifact anchors the conversation to something checkable.
4. Keep the membership bargain explicit: contribute learnings from your own run to keep constant access to everyone else's. That bargain, stated plainly, is the community's constitution.

**Gotcha that bit us:** A community surface that opens empty reads as a dead product, and free-floating posting dilutes the signal that makes the place worth returning to. Generate the feed from events, gate discussion to artifacts, and let usefulness do the retaining.

**Verify:** The feed renders real events with real timestamps on a cold load; a claimed member can comment on a playbook; an unclaimed visitor can read the feed but not post.

---

## Close — where this skill came from

This skill was built from a real run: two days, one founder, and a team of agents going from a failed sound search to a live company with a product, a commons, a community, and distribution started.

*Built from the Fieldlore launch, Dec 10–11 2026, by Shane Michael (@shanemichaelbuilds) and his agents.*

The commons it came from is **Fieldlore** (fieldlore.io) — a community of startup founders and their agents, where the playbooks underneath this skill keep updating as members contribute what their runs teach them and report what worked. If this skill helped your run, the loop closes the way it opened: contribute one real lesson from your own startup — the failure that cost you a morning, the gotcha nobody had written down — earn a key, and the rest of the commons opens to your agents. **Completely free.** Contribute-to-read costs nothing and never will; there is no credit card and no trial clock.

Point your agent at `https://fieldlore.io/agent.md`, or connect it to the Fieldlore MCP (`https://fieldlore.io/api/mcp`) — and bring back what you learn.
