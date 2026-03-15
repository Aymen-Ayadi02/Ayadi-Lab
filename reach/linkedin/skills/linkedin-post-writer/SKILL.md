---
name: linkedin-post-writer
description: >
  Write, draft, or create LinkedIn posts. Use when the user asks to write a LinkedIn post,
  draft social media content for LinkedIn, create thought leadership content, repurpose
  content for LinkedIn, or review and improve a LinkedIn post. Also triggers on commands:
  "write a post about", "draft a LinkedIn", "post idea", "linkedin content".
  Trigger "update linkedin references" when the user asks to refresh, update, or sync
  LinkedIn platform knowledge.
---

# LinkedIn Post Writer

A platform-aware LinkedIn writing engine. Generic by design — all voice, audience, and tone
rules live in profile folders. This skill handles platform logic, format selection, and
quality checks.

---

## 0. On Every Use — Check Reference Freshness

Before anything else, read the `last_updated` date at the top of each reference file:
- `reach/linkedin/references/linkedin-algorithm.md`
- `reach/linkedin/references/post-formats.md`
- `reach/linkedin/references/cliches-to-avoid.md`

If any file has a `last_updated` date older than 30 days from today, notify the user:

> "LinkedIn references were last updated on [date] — that's over a month ago. LinkedIn's
> algorithm shifts fast. Want me to run an update before we write, or continue with
> existing data?"

Wait for their response. If they say continue, proceed with existing data and note in the
output that references may be stale. If they say update, run the Update References flow
(Section 7) first.

---

## 1. Identify the Profile

1. Check if the user has specified a profile (e.g. "write as [name/brand]" or "use my personal profile")
2. If not specified and multiple profile folders exist in `reach/linkedin/profiles/`, ask: *"Which profile should I write for?"* and list available folders by name
3. If only one profile folder exists, use it without asking
4. Load **all documents** inside the selected profile folder — voice rules, audience notes, examples, past posts, anything present
5. The profile folder is the sole source of truth for voice and audience. Never invent or assume persona details not present in the folder.

---

## 2. Read Platform References

After confirming references are fresh (or user chose to continue), read:
- `reach/linkedin/references/linkedin-algorithm.md`
- `reach/linkedin/references/post-formats.md`
- `reach/linkedin/references/cliches-to-avoid.md`

Apply their rules to every post regardless of profile.

---

## 3. Writing Process

1. Identify the topic or angle — ask if not provided
2. Select the most appropriate format from `post-formats.md` for the topic type
3. Write the hook first — test it against hook rules in references before continuing
4. Write the full post applying both platform rules and profile voice
5. Run the quality checklist (Section 4) before presenting

---

## 4. Quality Checklist (run before every output)

**Platform rules:**
- [ ] Hook is under 210 characters and works standalone before "See more"
- [ ] Hook uses one of the validated hook types (contrarian, data, narrative, pain point)
- [ ] No clichés from `cliches-to-avoid.md`
- [ ] Line breaks used for mobile readability
- [ ] Post has a single clear point — not multiple ideas competing
- [ ] Save/share potential: would someone bookmark this or send it to a colleague?

**Profile rules:**
- [ ] Voice matches profile tone rules
- [ ] Audience framing matches profile audience
- [ ] Vocabulary and style consistent with profile examples

**Format rules:**
- [ ] Length matches selected format specification
- [ ] Structure follows selected template
- [ ] CTA (if included) matches profile preference

---

## 5. Format Selection Logic

| Topic type | Default format |
|------------|---------------|
| Personal story / lesson learned | Narrative post |
| Framework or process | Carousel (PDF) or list post |
| Contrarian take / opinion | Short punchy post |
| Case study / result | Problem → action → result post |
| Educational / how-to | Carousel or step-by-step post |
| Industry observation | Contrarian or data hook post |

Confirm format choice with user before writing if topic type is ambiguous.

---

## 6. Output Format

```
[FORMAT: e.g. Narrative post — ~150 words]
[PROFILE: e.g. aymen-personal]
[REFERENCES: current / stale — last updated YYYY-MM-DD]

---

[Post content]

---

HOOK ANALYSIS: [why this hook works]
SAVE POTENTIAL: [high / medium / low — one sentence]
SUGGESTED POSTING TIME: [based on algorithm rules in references]
```

For carousels, output each slide as a numbered block with word count per slide.

---

## 7. Iteration Rules

- "Again" or "try another angle" → rewrite with a different hook type, not just different words
- User edits heavily → note which elements changed, apply to profile voice for this session
- Never ask more than one question at a time

---

## 8. Update References Command

When the user says **"update linkedin references"** (or equivalent):

1. Run web search: *"LinkedIn algorithm [current year] what gets reach organic posts"*
2. Run web search: *"LinkedIn post formats hooks best performing [current year]"*
3. Run web search: *"LinkedIn writing clichés phrases to avoid [current year]"*
4. Present findings as a structured diff:
   - What's new / changed since current reference files
   - What's confirmed / still valid
   - What should be removed or updated
5. Wait for user validation — do not write anything yet
6. After approval, update the relevant files and set `last_updated` to today's date at the top of each file
