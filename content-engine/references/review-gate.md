# The Review Gate — panel composition and pre-ship checklist

Reference for Content Engine Phase 4. Standing process since 2026-09-22 in the Spotd operation: **no post ships without clearing the panel** — slides, caption, hashtags, and music together. The panel is a saved, repeatable workflow (`spotd-content-review` in the original operation), not an ad-hoc "someone look at this."

## The four reviewers

Each reviewer has exactly one job. A reviewer who does two jobs does neither — the copy editor doesn't get to overrule the local on what rings true, and the strategist doesn't get to wave through a spelling error because the hook is strong.

| Reviewer | Their one question | What they hunt |
|---|---|---|
| **Growth strategist** | Will this travel? | Weak first line, no save/share reason, wrong audio energy, deck structure that loses swipers (e.g. identical text-only middle slides) |
| **Target-audience local** | Does this read true to someone who lives there? | Wrong neighborhood framing, tourist voice, claims a local would know are off, featuring the same businesses over and over |
| **Copy editor** | Is the copy clean and in voice? | Spelling, grammar, Night Desk violations (puns, verdict lines, decorative name-drops), caption anatomy, hashtag counts |
| **Contrarian critic** | Why should this NOT ship? | Stale or unverifiable claims, overclaiming, confusion, embarrassment risk, "the owner will hate this because…" |

## How a run works

1. **Evidence is the rendered deck.** The panel inspects the actual slides as images — never a caption file, a description, or list thumbnails. A gate that reads *about* slides passes broken slides: wrong order, wrapped pills, joke headlines, a landscape file in a portrait deck.
2. **Each reviewer returns a verdict: ship / tweak / rethink.** One rethink stops the line until the concern is resolved or explicitly overruled by the human.
3. **Concerns get dispositions, in writing.** The cautionary run: the panel returned overall *tweak*, with three of four reviewers flagging identical text-only middle slides as a swipe-retention risk. The fix rebuilt one slide and the concern was treated as closed. It wasn't — the flag described slides 2–4, not slide 4. A concern is closed only by a fix that addresses what was flagged, or by a recorded decision to accept it.
4. **Revisions are diffed against the verified-facts list** (Phase 2). Compression is where facts die: a qualifier dropped in a rewrite ("select wines" becoming "wines") makes the slide claim something verification never approved. A revision that changes a verified detail is a new defect and goes back through verification, not just back through the panel.
5. **The gate does not verify facts.** If a claim isn't on the source list with a live primary source, the panel's job is to bounce the post back to Phase 2 — never to bless it. Four reviewers polishing an unverified price is the failure mode this separation exists to prevent.
6. **Approval is a separate, human step.** The gated deck goes to the owner's review board; **every card shows the source for its facts**. Board approval is the publish authorization. Since 2026-12-08 in the Spotd operation, board-approved content is then published across all platforms — approval is per-post, not per-platform.

## Pre-ship checklist (the gate runs this verbatim)

- [ ] Every claim on every slide is on the per-claim source list, verified against the subject's own current site/socials, inside the 7-day freshness window
- [ ] Every photo eyeballed against the business it claims to show; one photo per slide; no photo repeats in the deck
- [ ] Slide files inspected: dimensions exactly 4:5 (1080×1350) Instagram / 9:16 TikTok; no landscape interlopers
- [ ] Headline on every card = the subject's name; hook in the pill; every pill renders on ONE line
- [ ] No date string on any slide
- [ ] Voice pass on slide text AND caption: lede first, no puns/verdict lines, no decorative name-drops, no verification sentence in the caption
- [ ] Caption: hook first line, short paragraphs, exactly one CTA pointed at the measured conversion, platform-correct link line, hashtags counted (IG 5–8 / TikTok 3–5) and at the end
- [ ] Location tagged (Instagram); business tags only on confirmed handles
- [ ] Track verified for the account type and locked at build time (TikTok: CML-verified + favorited — see `platform-gotchas.md`)
- [ ] Slide files named with 01–NN order prefixes
- [ ] Panel record complete: four verdicts, concerns, dispositions; revision diffed against the facts list
- [ ] Owner approval on the board, sources visible on the card

## After the gate

Publishing and post-publish verification are Phase 7 — the gate's approval is not the finish line. The live post gets read back (visibility, caption, rendered hashtags), the tracker gets updated in the same pass, and any error found live feeds the learnings log (Phase 8) so the checklist grows the specific line that would have caught it.
