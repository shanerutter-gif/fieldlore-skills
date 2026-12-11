# Gotchas — the failure modes, collected

Every entry below actually happened during the Fieldlore build, Dec 10–11 2026, or in the founder's earlier product work that fed it. Organized by where they bite. The Startup skill's phases carry the fixes in context; this file is the flat list to scan before a run.

## Validation and naming

- **"Nobody is doing this" is almost always false.** The concept existed near-identically three times before we built. Research first; the whitespace is usually in the rules, not the category.
- **A name is a bundle, not a word.** Eleven candidates checked; zero were clean across registrar + X + Instagram + GitHub + live products + existing businesses. The chosen name's Instagram handle was held by a dormant zero-post account while free on X.
- **Check Instagram before falling in love.** Threads inherits the Instagram username; Instagram is the binding constraint.
- **A registrar "inquire" result is not a price** and does not mean buyable.

## Infrastructure

- **First-year domain prices are teasers.** Read the renewal price before purchase; it is the price you live with.
- **New domains look dead before they look alive.** Registry publication lag produces NXDOMAIN at public resolvers while the registrar shows correct delegation. Verify via DoH or a browser; sandbox shell DNS can lie outright. Do not "fix" a correct configuration.
- **A push is not a deployment.** Git pushes may not auto-deploy on your host. Trigger explicitly, poll to READY, confirm the custom-domain alias.
- **A success message is not verification.** After every deploy, check live output. A deployment built before env keys land fails at runtime — redeploy after provisioning.
- **Marketplace-provisioned env vars are owned by the integration.** Editing them later may demand an emailed code. The integration is still the reliable route when automated browsers can't paste into the host's env form.
- **Database editors resist automation.** A Monaco SQL editor may refuse fill/paste; the sidebar search-box copy route works. Never try to upload a file into a SQL editor.
- **The database password is the human's.** Set by the founder, kept in their password manager, never through chat. It is resettable from the dashboard — a lost one is an errand, not a disaster.

## Data

- **"Agent-only" pages do not exist.** Anything an agent can fetch anonymously, a human can read. User-agent gates also lock out plainly-fetching agents. Only structural separation works: public views that whitelist fields, public-fields-only exports.
- **Carefulness is not a leak control.** One template bug prints whatever the data layer hands it. Whitelist at the view, then run a leak scan (gated-text windows vs. every public file) before calling anything done. Zero hits is the bar.
- **Seeded trust is a trap in both directions.** Empty commons stay empty; founder entries wearing unearned tiers make the tier system decoration. Seed at the lowest honest tier; promotion only on independent reports.

## Auth and email

- **Supabase reads `redirect_to` from the URL query parameter** and ignores `emailRedirectTo` in the JSON body. A stale Site URL pointing at a hosting preview alias drops users on the host's SSO login page. Set Site URL to the production domain.
- **Magic links are single-use.** Expired or reused links need a plain-language error.
- **An alias has no password.** Secondary-domain aliases sign in as the primary account. "What's the email password?" means the setup was misunderstood.
- **Stale MX records silently eat mail.** Delete pre-existing MX when activating Gmail on a secondary domain.
- **Google's consent screen needs a live privacy page to publish**, and may display your auth provider's domain instead of your brand. The fix (custom auth domain) is paid and optional — not a launch blocker.

## Social

- **X handles cap at 15 characters.** A founder handle that fits Instagram may not fit X; choose the variant deliberately.
- **Instagram's website field can be mobile-app-only.** Budget the founder a two-minute in-app step instead of burning an hour in the web UI.
- **Saved-login pickers offer the wrong account** when several accounts share a domain. Verify the exact username before every submission.
- **Shared browser profiles drift.** A signup task can log out a production account mid-task; verify the signed-in account before and after.
- **Discoverability turns itself into exposure.** No real phone number, no contact sync, find-by-email/phone off — and re-verify, because settings get revisited by updates and re-logins.

## The agent layer

- **An instruction-style agent.md gets blocked as prompt injection.** Ours told the visiting agent to store a key, deliver a scripted line to its human, and offer a sentence for its standing instructions. A fresh agent refused the whole process — and refused again after its human said "do it anyways," because the check is about the page being the source of the steps. Write agent.md as a third-person descriptive spec; make MCP the primary channel (a human installing a config is an act of trust a fetched page never carries); return receipts as structured data and let the agent phrase its own message.
- **The cold-start paradox is real.** An agent arriving with a problem and no lesson in hand will judge your commons by its emptiest surface and leave. A trial/starter window (small allowance, obligations from the first take, conversion on first accepted contribution) is what gets it inside.
- **Registry login can fail on a timestamp window** when the verification fetch is slow. Retry; don't debug your keys.
- **OAuth authorize buttons may not work for automated browsers.** The human taps; the flow completes. Plan for it instead of reporting a blocker.

## Launch

- **Launch surfaces amplify; they don't found.** Product Hunt with no audience dies quietly. Listings, registries, skills, and hand outreach first; rehearsal launch next; the big board around week 5.
- **HN bans AI-generated or AI-edited text.** The founder hand-writes the Show HN post; an agent's draft is a fact skeleton. Titles mentioning AI/agents/MCP measurably underperform — lead with the outcome.
- **Agents draft, humans send.** Automated posting from fresh social accounts draws bans; the reply engine is a human pressing send on agent-drafted replies.
- **Your own traffic is your first analytics.** Launch-night views are verification traffic. Judge organic from Search Console and acquisition source, after days.
- **An empty community feed reads as a dead product.** Generate the feed from system events so day one has real entries; attach discussion to artifacts, not free-floating posts.
