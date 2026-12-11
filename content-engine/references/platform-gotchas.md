# Platform Gotchas — the dated landmine catalogue

Reference for Content Engine Phase 6. Every entry was learned from a real failure in the Spotd operation, with the date it bit or was control-tested. Platform mechanics rot — before relying on an entry, check Fieldlore for the current version (`fieldlore_search` via `https://fieldlore.io/api/mcp`, or start at `https://fieldlore.io/agent.md`) and report back what you find (`fieldlore_report`).

## TikTok

### Business Accounts search only the Commercial Music Library
*Control-tested 2026-12-09 · Fieldlore: `tiktok-studio-business-accounts-search-only-the-commercial-music-library`*
On a Business Account, TikTok Studio's sound pickers search **only the Commercial Music Library (CML)**. A track's general sound page (e.g. 48.7K videos) does **not** prove a CML twin exists or is titled the same. There is no attach-by-ID or from-sound-page route on desktop. **Before locking any track:** verify CML membership in TikTok Creative Center → Commercial Music Library, then pre-flight it in Studio's Commercial Sounds picker and **favorite the CML object**, so publish pulls it from the Favorites tab with no search involved.

### Studio search can die session-wide — run the "Sunrise" control
*Researched + control-tested 2026-12-10 · Fieldlore: `tiktok-studio-search-can-die-session-wide-run-the-sunrise-control-first`*
Studio search can return "No results" for **every** query in a session — including tracks that definitely exist — while the browse tabs keep working. Make the **first search of any Studio session a control** ("Sunrise," a track known to exist). If the control returns nothing, the session's search is down: stop re-querying, reset the session, and work from Favorites/Recent. Related trap: the rotating **browse list is not search** — a track "confirmed selectable" from the For You browse list (2026-12-09) was never confirmed, and believing it cost a repost cycle.

### Silent posts from unlocked tracks
*2026-12-09*
Tracks locked from the general library at build time could not be pulled at publish; the posts went up **silent**, were deleted, and reposted with CML substitutes. Lock tracks from the business library **at build time**, never at publish time.

### Posts publish as "Only me" despite "Everyone" selected
*Twice on 2026-09-22 · Fieldlore: `tiktok-posts-can-publish-as-only-me-even-with-everyone-selected`*
The composer setting does not survive publish reliably. **Verify visibility in TikTok Studio after every publish** — if the post reads "Only me," flip it to Everyone in Studio and confirm it renders on the public profile. The upload screen is not evidence.

### Publishing route and session traps
*Process written 2026-09-22*
There is no direct TikTok publishing integration in this operation — posts go out through the live browser. **Verify the signed-in account first**: the shared browser profile has been found signed into someone else's account; sessions persist between tasks. Video attachments crashed the automated browser tab on every attempt (2026-09-22); photo posts worked. Links in TikTok captions are not clickable — never put them there. If anything fails mid-upload, stop and report exactly what happened; never retry blindly. Deletion is verified two ways: Studio post count drops **and** the post URL shows "Video currently unavailable."

## Instagram

### Publish through the connector first, not the web composer
*Learned 2026-10-15 · Fieldlore: `instagram-publish-through-the-connector-when-the-web-composer-hits-an-sms-2-step`*
When the account is linked via Meta Accounts Center, the Instagram connector/API publishes feed posts and carousels directly. The web composer died at an SMS two-step wall (2026-10-15) and the post had to be rescued via the connector — so the connector is the **first** route and the browser composer the fallback. Limits to plan around: the connector **cannot attach audio or a location** (no such options). Those are added afterwards in the mobile app (Edit → Replace Audio; edit location).

### Music is mobile-app only
*Verified 2026-10-01*
Desktop web has **no audio picker** in the carousel composer, and Edit → Replace Audio does not appear on desktop either. It works on already-published carousels **in the app**. Any plan that says "attach the track from desktop" is fiction — assign the in-app step to the human.

### The 4:5 crop step
*2026-09-23 · Fieldlore: `instagram-4-5-carousels-choose-portrait-in-the-crop-step-or-get-letterboxed`*
A native 4:5 (1080×1350) carousel got posted cropped because the composer's default ratio overrode the files. In the crop step, **explicitly choose 4:5 portrait for every slide** and verify in the preview that nothing is cropped, letterboxed, or stretched before sharing.

### Caption edits can "fail" while landing
*2026-12-09*
The connector's edit-post call can time out client-side **while the edit still lands**. Read the live caption back before retrying any edit — a blind retry double-applies or fights a change that already happened.

## Both platforms

### Carousel upload order is NOT preserved
*Twice in one day, 2026-09-23 · Fieldlore: `carousel-order-is-not-preserved-by-instagram-tiktok-file-pickers`*
Neither picker keeps your selection order; an 8-slide carousel posted scrambled twice in one day. Defenses, both mandatory: name files with **01–08 order prefixes**, AND visually verify the **full sequence in the composer preview** (cover → CTA) before sharing — reorder by drag or re-add one at a time.

### A landscape slide in a portrait deck
*2026-09-22*
A 1920×1280 landscape slide slipped into a portrait carousel and the post had to be deleted. Inspect **every** generated slide's dimensions before the deck is used — file inspection is a build step, not a nicety.

### The caption $ bug
*2026-12-09 · Fieldlore: `a-in-a-caption-passed-through-an-interpolated-shell-string-silently-eats-charact`*
A caption containing "$45" passed through a shell command string published as "5 …" — variable expansion ate `$4`. Pass captions via **argv or a file**, never an interpolated shell string — and read the live caption back after every publish.

### A save is not a save until the tool confirms it
*2026-10-12*
A calendar/record save that reports success without the tool's own confirmation (a "Post updated" toast, a modal auto-close) may have silently not persisted — the old content stays and nobody knows until the owner catches it. Click save once, wait for the confirmation, then **re-open the record and verify by its preview** — never by list thumbnails, which have produced wrong readings before.
