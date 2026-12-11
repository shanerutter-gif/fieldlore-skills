# Social setup — handles, dual accounts, and the privacy rules

Reference for SKILL.md Phase 10. Worked example throughout: Fieldlore's accounts, decided and checked Dec 11 2026.

## The order of operations (do not reorder)

1. **Instagram first.** A Threads account's username *is* the Instagram username — you cannot choose them independently. Instagram is therefore the binding constraint on the whole bundle, and the check everyone skips.
2. **Then Threads** (it inherits whatever Instagram gave you).
3. **Then X** (independent namespace; dots are **not** allowed in X handles, while they **are** allowed on Instagram/Threads).

Check all three for every candidate **in one pass, before registering any of them** — availability drifts between the research day and the signup day. This is Phase 2's bundle rule applied a second time.

## Validate your checker with a control

Before trusting any availability result, run your method on a handle you **know** is taken. Our control: `@shanemichael` — taken on Instagram (a real profile, 52 followers) and taken on X (an account from March 2008). If your search method reports the control as free, the method is broken, not the handle. (Working methods: Instagram's own account search; direct profile fetches for X. Note that X can refuse to load entirely for automated/cloud browsers — an error page is *no data*, not "available.")

## The real availability table (Dec 11 2026)

| Handle | X | Instagram | Threads | Outcome |
|---|---|---|---|---|
| `@shanemichael` | Taken (2008 account) | Taken | Taken (via IG) | Dead — the obvious founder handle was gone on both. |
| `@shanemichaelbuilds` | Free | Free | Free | **Chosen — founder persona, all three platforms.** |
| `@shanemichaelmakes` | Free | Free | Free | Fallback. |
| `@shanemichaelworks` | Free | Free | Free | Fallback. |
| `@fieldlore` | Apparently unregistered | **Taken** — dormant unrelated profile, 0 posts | Follows IG → taken | Brand could not use it on IG/Threads. |
| `@fieldlore.io` | n/a (dots illegal) | **Free** | Free | **Chosen — brand on Instagram/Threads.** |
| `@fieldlorehq`, `@getfieldlore`, `@fieldloreapp` | — | Free | Free | Held as fallbacks; the dotted exact-name beat all of them. |

## Dual accounts: founder + brand

Run both. The growth research behind this (X + Threads scaling study, Dec 2026) is consistent: a **founder-face account materially outperforms a logo-only account**, because on both platforms **replies are the growth engine** and replies from a person get answered. The brand account carries product announcements and the canonical handle; the founder account carries the building-in-public work and the conversations.

**Persona naming when the founder needs separation** (a day job, an employer, a public profile they don't want merged with the venture):

- Use a **real-person name with no surname**: Fieldlore's founder persona is **"Shane Michael"** — the founder's actual first + middle name. It reads as a real person in DMs and partnership threads (a bare first name or a coined handle reads low-trust), while keeping the legal surname — and the searchable link to the day job — out of it.
- A single real first name alone was rejected for exactly that trust reason; a full legal name was rejected for separation. First + middle was the deliberate middle.
- Be honest about the limit, to yourself and the founder: a persona is a **veil, not a vault**. It provides separation from casual discovery, not anonymity against anyone determined. Never fabricate a bio, credentials, or history for the persona — the name is real, the work is real, only the surname is absent.
- An **aged, clean existing account** beats a day-one account if the founder has one — new accounts start with the least distribution and the most scrutiny.

## The privacy rules (standing, non-negotiable)

Set by the founder at signup time; apply them to every account, every time:

1. **Never use the founder's real phone number** for any of these signups. Not for verification, not "just this once."
2. **Domain email addresses only** — brand account on the brand's alias, founder persona on its own alias (e.g. `michael@fieldlore.io`). Both land in the same inbox (Phase 4), so nothing is lost and no personal mailbox is exposed.
3. **No contact syncing, ever.** Decline every "find friends," "sync contacts," and address-book prompt, at signup and in settings afterward. The founder does not want the accounts discoverable through anyone's contacts — theirs or other people's.
4. Passwords go through a **secure vault flow**, never through chat, never invented-and-held by the agent. Email verification codes come through the protected code flow for the specific site and challenge.

## The date-of-birth stop

Instagram's signup form (`instagram.com/accounts/emailsignup/`) **requires a birthday** — month, day, year — before it will proceed. Rules:

- **Never invent one.** Not the founder's real one from memory, not a plausible fake, not the company's founding date (a Dec 2026 "birth" reads as a newborn and Meta rejects it as underage).
- Stop the signup, and ask the human for the date to use **for each account separately** (the founder account and the brand account may legitimately differ — the human decides).
- This is a hard stop, not a delay tactic: both Fieldlore signups paused at exactly this field, with everything else filled, until the founder answers.

## X signup hazards (learned live)

- **`x.com` can hard-block automated browsers** (connection-level errors, bot walls) while loading fine in a normal browser. A blocked load is *no data* — it proves nothing about handles or signup routes.
- **`twitter.com` signup offers only phone / Google / Apple** — there is no email form. Routes: Google signup with a Workspace account, then set email/handle in settings; or the human signs up personally. Pick with the human; remember rule 1 (no real phone) when the phone route is proposed.
- **Shared browser profiles hold one signed-in session.** A signup task in such a profile can **log out the existing account** (ours logged out a production account mid-task, and a whole earlier signup task expired while parked). Verify which account is signed in **before and after** any signup work, and never start a signup in a profile that's carrying a live session you can't afford to lose.

## Post-signup verification checklist

- [ ] Each profile URL resolves with the **exact** username and display name (brand: "Fieldlore"; founder: "Shane Michael").
- [ ] Threads profile resolves at `threads.net/@<handle>` and matches the Instagram username.
- [ ] Account email on file is a **domain** address; **no phone number** appears in any account's settings.
- [ ] Contact syncing / find-friends is **off** on every account.
- [ ] The site's footer/social links point at the **real** handles (Fieldlore's footer linked `x.com/fieldlore` and `threads.net/@fieldlore` before those accounts existed — fix the links to match reality, or create the accounts before you ship the links).
- [ ] Login credentials are in the vault, retrievable by the founder without the agent.
