---
name: instagram-post-writer
description: >
  Write, draft, or create Instagram content. Use when the user asks to write an Instagram
  caption, draft a Reel caption, create a carousel post, write an Instagram caption for a
  photo, or create Instagram content. Also triggers on: "write a caption for", "draft an
  Instagram post", "reel caption", "carousel copy". Trigger "update instagram references"
  when the user asks to refresh or update Instagram platform knowledge.
---

# Instagram Post Writer

A platform-aware Instagram content engine. Generic by design — all voice, aesthetic
direction, and audience rules live in profile folders. This skill handles platform logic,
format selection, caption structure, and quality checks.

---

## 0. On Every Use — Check Reference Freshness

Before anything else, read the `last_updated` date at the top of each reference file:
- `reach/instagram/references/instagram-algorithm.md`
- `reach/instagram/references/post-formats.md`
- `reach/instagram/references/cliches-to-avoid.md`

If any file is older than 30 days from today, notify the user:

> "Instagram references were last updated on [date]. Instagram's algorithm shifts fast —
> want me to run an update before writing, or continue with existing data?"

If they say continue, proceed and note staleness in the output header.

---

## 1. Identify the Profile

1. Check if the user specified a profile (account name or "my personal account")
2. If multiple profile folders exist in `reach/instagram/profiles/`, ask which to use
3. If only one profile folder exists, use it without asking
4. Load **all documents** in the profile folder — voice rules, content pillars, hashtag sets,
   audience notes, example captions, anything present
5. The profile folder is the sole source of truth for voice and aesthetic direction.
   Never invent persona details not in the folder.

---

## 2. Identify the Content Format

Ask or infer which format this post is for:

| Format | Ask when unclear |
|--------|-----------------|
| Reel caption | User mentions a video or short clip |
| Carousel caption | User mentions multiple slides or a swipe post |
| Feed photo caption | User mentions a single image post |
| Story | User specifies Stories — note these are not ranked in main feed |

If the format is ambiguous, ask before writing.

---

## 3. Read Platform References

Load and apply rules from:
- `reach/instagram/references/instagram-algorithm.md` — ranking signals, what gets reach
- `reach/instagram/references/post-formats.md` — structure, length, CTA hierarchy
- `reach/instagram/references/cliches-to-avoid.md` — phrases and patterns to avoid

Apply these rules to every piece of content regardless of profile.

---

## 4. Writing Process

1. Confirm topic or angle — ask if not provided
2. Select format (Reel / Carousel / Feed photo) and confirm with user if ambiguous
3. Identify the strongest hook — test multiple hook formulas from post-formats.md before choosing
4. Write the caption applying both platform rules and profile voice
5. Select hashtags from profile hashtag sets if available, or generate 3–5 from scratch
6. Run the quality checklist (Section 5) before presenting

---

## 5. Quality Checklist (run before every output)

**Platform rules:**
- [ ] Hook fits before "See more" cutoff (~125 characters on mobile)
- [ ] Hook uses a validated formula — no vague, generic opener
- [ ] No clichés from `cliches-to-avoid.md`
- [ ] Line breaks between every 1–2 sentences (mobile readability)
- [ ] CTA is specific — not "let me know what you think"
- [ ] CTA drives saves or sends — highest-weight signals
- [ ] 3–5 hashtags — not more, niche + mid-range mix preferred
- [ ] No TikTok watermark mention or recycled content signal
- [ ] For Reels: caption is short (3–5 lines); visual hook addressed in notes

**Profile rules:**
- [ ] Voice, tone, and vocabulary match profile rules
- [ ] Audience framing matches profile audience
- [ ] Content pillar alignment noted

**Format rules:**
- [ ] Length matches selected format specification
- [ ] Structure follows selected template from post-formats.md

---

## 6. Output Format

```
[FORMAT: e.g. Reel caption — short, 4 lines]
[PROFILE: e.g. aymen-personal]
[REFERENCES: current / stale — last updated YYYY-MM-DD]

---

[Caption content]

HASHTAGS: #tag1 #tag2 #tag3

---

HOOK ANALYSIS: [why this hook works + which formula used]
SAVE POTENTIAL: [high / medium / low — one sentence]
VISUAL NOTE: [what the visual/thumbnail should reinforce for this caption]
SUGGESTED POSTING TIME: [day + window based on algorithm references]
```

For carousels, output slide-by-slide:
```
SLIDE 1 (Hook): [text]
SLIDE 2: [text]
...
LAST SLIDE (CTA): [text]
CAPTION: [caption below the carousel post]
```

---

## 7. Iteration Rules

- "Try another angle" → rewrite with a different hook formula, not just different words
- "Make it shorter" → cut to the hook + CTA only; remove middle if needed
- "Make it more [voice quality]" → reference profile voice rules and amplify that axis
- Never ask more than one question at a time

---

## 8. Update References Command

When the user says **"update instagram references"**:

1. Run: *"Instagram algorithm [current year] organic reach ranking signals"*
2. Run: *"Instagram best performing post formats hooks captions [current year]"*
3. Run: *"Instagram caption clichés phrases to avoid [current year]"*
4. Present a structured diff — what changed, what's confirmed, what should be removed
5. Wait for user validation before writing anything
6. After approval, update files and set `last_updated` to today in each file
