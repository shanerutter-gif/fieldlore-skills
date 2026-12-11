# Voice and Copy — "The Night Desk" rule set

Reference for Content Engine Phases 1 and 5. The voice was locked 2026-12-04 for the Spotd operation after two earlier approaches were tried: a "regular local" lane (superseded) and a deadpan voice (rejected outright by the owner — "kinda stinks"). The model is a news desk, not an app: Eater and local-news digests, not other brands' social accounts.

## The voice rules

1. **Headline lede first.** The opening line is the news, stated plainly. No tease, no throat-clearing, no "you won't believe."
2. **Facts in descending order:** what, when, how much, where. A reader who stops after two lines still has the story.
3. **Corrections are posted, not quietly edited.** A wrong fact gets a visible correction. (Platform edits still happen for mechanics — see SKILL.md Phase 7 — but the *record* is never silently rewritten.)
4. **No dry asides. No verdict punchlines. No puns, no jokes.** This applies to captions **and to the text printed on slides** — headlines, pills, fact lines, engagement slides (extended to slides explicitly, 2026-12-07, after joke copy was found still sitting on slide headlines). The facts carry the post; if a post needs a joke to work, the fact selection is wrong.
5. **Sourcing is process, not copy.** Facts are verified against primary sources and the sources are recorded on the review card — but **no "Source: …" / "verified on their website" sentence appears in a published caption** (owner correction, 2026-12-07: it reads weird to readers). Never let the verification apparatus leak into the reader's experience.
6. **Name-drop rule** (2026-12-07): a person's name runs **only when that person is the news**. No named individuals as decorative color — the killed example was a caption crediting a named chef for cutting fish to order at the bar, when the owner didn't know the chef and the name added nothing. Generic descriptors ("chef-owned," "family-run") are fine. This is not a blandness rule: facts and the deal carry the post.

## Caption anatomy

```
[lede — the news, one line]
[short paragraphs, real line breaks: the facts, descending]
[one CTA]
[link line, per platform]
#hashtags (counted, at the end, never a wall)
```

- **One CTA only, pointed at the one conversion you measure.** If growth is measured in installs, every CTA pushes installs — a website-signup CTA on an install-measured account splits attention and cannibalizes the conversion (Fieldlore playbook: `social-ctas-sending-people-to-the-website-instead-of-the-app`).
- **Hashtags:** Instagram 5–8 targeted (local + niche + one or two mid-tail). TikTok 3–5. Never a wall on any platform.
- **Location:** tag a location on every Instagram post (the city or the featured business). Tag businesses only on **confirmed** handles — never guess a handle.
- **Audio:** every post gets platform audio matched to the content's energy (trending sound on TikTok; music on Instagram carousels) — subject to the Phase 6 mechanics for actually attaching it.

## Per-platform link rules

| Platform | Link treatment |
|---|---|
| TikTok | No links in captions (not clickable). End with the link-in-bio line. |
| Instagram | Link-in-bio line. |
| X / Threads / LinkedIn / Nextdoor | The "find more" line **plus** the real UTM-tagged link. |

## Caption transport (the $ rule)

Captions are data, not shell strings. Pass them to any tool via **argv or a file, never interpolated into a shell command string**: a caption containing "$45" published as "5 Girl Dinner" because the shell expanded `$4` as a variable (2026-12-09). Then read the live caption back after publish — transport rules fail silently; read-backs don't.

## Commenting copy rules

Comments are published copy in the same voice. (Volumes and priorities: SKILL.md Phase 8.)

- **On your own posts:** factual Night Desk replies — a pick, a time, a price. Same-day.
- **On other accounts' posts:** appreciative, and about **that account and that post only** — varied, specific to what they posted ("looks great," "what a deal," "we'll be checking this out"). **Never name, recommend, or link a third party under someone's post** (rule reversed 2026-12-10 after the owner flagged live counterexamples). The accounts you comment under are partnership prospects, not billboards.
- **Banned everywhere:** generic hype, puns, snark, meme formats, forced slang, hashtag spam, self-promo links, copy-paste repeats, arguing, shading competitors.
