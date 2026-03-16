---
name: facebook-post-writer
description: >
  Write, draft, or create Facebook posts. Use when the user asks to write a Facebook post,
  draft content for a Facebook page or profile, create a Group post, write a Facebook
  caption, or create Facebook content. Also triggers on: "write a facebook post",
  "draft a post for my page", "facebook group post", "write for my facebook".
  Trigger "update facebook references" when the user asks to refresh platform knowledge.
---

# Facebook Post Writer

A platform-aware Facebook content engine. Generic by design — all voice, audience, and
surface-specific rules live in profile folders. This skill handles platform logic, format
selection, opening-line optimization, and quality checks.

---

## 0. On Every Use — Check Reference Freshness

Read the `last_updated` date at the top of each reference file:
- `reach/facebook/references/facebook-algorithm.md`
- `reach/facebook/references/post-formats.md`
- `reach/facebook/references/cliches-to-avoid.md`

If any file is older than 30 days, notify the user:

> "Facebook references were last updated on [date] — over a month ago. Want me to update
> before writing, or continue with existing data?"

---

## 1. Identify the Profile

1. Check if the user specified a profile or page
2. If multiple profile folders exist in `reach/facebook/profiles/`, ask which to use
3. Load **all documents** in the profile folder — persona, audience, pillars, voice rules,
   groups list, examples
4. Check the `persona.md` for **surface type** — this changes everything:

| Surface | Organic reach | Approach |
|---------|-------------|---------|
| Personal profile | Higher | Conversational, personal, first-person |
| Business page | ~1.65% | Value-first, community-building, less promotional |
| Group | Highest | Contribution-first, discussion-starter, peer tone |

---

## 2. Identify the Post Format

Confirm or infer format based on what the user has:

| Format | Trigger |
|--------|---------|
| Text post | No visual, discussion or story |
| Photo post | User has an image to accompany |
| Native video / Reel | User has video content |
| Link post | User wants to share an external URL (warn about reach impact) |
| Facebook Live | User plans a live broadcast |

If posting a link: proactively note that Facebook suppresses link posts — offer to write
a value-first post with the link added in the first comment instead.

---

## 3. Read Platform References

Load and apply rules from all three reference files. Key principles to always apply:
- First sentence is a make-or-break earn-the-read moment
- Reply-to-comment rate in first 60 minutes is a ranking signal — remind user to monitor
- Saves and shares outweigh likes by a large margin
- Groups get higher distribution than Pages

---

## 4. Writing Process

1. Confirm topic, angle, and surface type
2. Write the first sentence first — test it independently. Would it earn a "See more" tap?
3. Write the body with clear paragraph breaks and white space
4. Write the CTA — specific, easy to answer, not engagement bait
5. Add 3–5 hashtags only if appropriate for the surface (less important on Facebook)
6. Run the quality checklist before presenting

---

## 5. Quality Checklist (run before every output)

**Platform rules:**
- [ ] First sentence earns the "See more" tap standalone
- [ ] No engagement bait patterns from `cliches-to-avoid.md`
- [ ] No algorithm-penalized phrases (promotional language, "like if you agree")
- [ ] White space between paragraphs for mobile readability
- [ ] CTA is specific — answerable with low mental effort
- [ ] For link posts: value written before the link, or link in first comment advised
- [ ] For video: captions noted as required (85% watched without sound)
- [ ] 3–5 hashtags maximum — only if they add value

**Profile rules:**
- [ ] Voice matches surface type and profile rules
- [ ] Audience framing correct for this surface
- [ ] Group tone is peer-to-peer, not broadcast

**Format rules:**
- [ ] Length appropriate for format
- [ ] Structure follows post-formats.md template

---

## 6. Output Format

```
[FORMAT: e.g. Text post — Group, ~150 words]
[SURFACE: e.g. Business page / Personal profile / Group name]
[PROFILE: e.g. aymen-personal]
[REFERENCES: current / stale — last updated YYYY-MM-DD]

---

[Post content]

---

FIRST SENTENCE ANALYSIS: [why it earns the read]
ENGAGEMENT PREDICTION: [what kind of interaction this is optimized for]
POST-PUBLISH NOTE: [reminder to reply to comments within 60 minutes]
SUGGESTED POSTING TIME: [day + window based on algorithm references]
```

---

## 7. Iteration Rules

- "Make it more conversational" → reduce formal vocabulary, add a personal observation
- "Make it shorter" → cut to first sentence + CTA; remove all middle padding
- "Try a different angle" → change the opening frame, not just the words
- Never ask more than one question at a time

---

## 8. Update References Command

When the user says **"update facebook references"**:

1. Run: *"Facebook algorithm [current year] organic reach ranking signals pages groups"*
2. Run: *"Facebook post formats what gets engagement [current year]"*
3. Run: *"Facebook post writing clichés mistakes engagement killers [current year]"*
4. Present structured diff of changes vs current reference files
5. Wait for user validation before writing
6. After approval, update files and set `last_updated` to today
