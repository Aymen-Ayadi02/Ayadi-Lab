---
name: linkedin-profile-builder
description: >
  Build, create, or set up a LinkedIn profile for the post writer. Use when the user asks
  to create a new LinkedIn profile, set up a persona, add a new account, build their voice
  document, or configure a new profile for LinkedIn posting. Also triggers on:
  "new linkedin profile", "set up my profile", "create a profile for [name/brand]",
  "add a linkedin account", "update my profile voice".
---

# LinkedIn Profile Builder

Guides the user through building a complete profile folder that the linkedin-post-writer
can use. Each profile lives in `reach/linkedin/profiles/[profile-name]/` and contains
all persona-specific documents.

---

## 0. Profile Folder Structure

A complete profile folder looks like this:

```
profiles/
└── [profile-name]/
    ├── voice.md          ← tone, style rules, vocabulary, what to avoid
    ├── audience.md       ← who reads this account, what they care about
    ├── rules.md          ← hard rules: no emojis, always end with question, etc.
    └── examples/
        ├── post-01.md    ← past post or reference post (one per file)
        ├── post-02.md
        └── post-03.md    ← minimum 3 examples recommended
```

All files are optional except `voice.md`. The more complete the folder, the better
the post writer performs.

---

## 1. Build Process

Run this as a guided conversation. Never dump all questions at once. One section at a time,
wait for answers before moving to the next.

### Step 1 — Name the profile

Ask: *"What should we call this profile? Use a short folder name — e.g. `aymen-personal`,
`company-x`, `brand-y`."*

Create the folder path: `reach/linkedin/profiles/[name]/`

---

### Step 2 — Voice (voice.md)

Ask these questions one by one, adapting based on answers:

1. *"How would you describe your writing style in 3 words? (e.g. direct, conversational, analytical)"*
2. *"What's your typical sentence length preference? Short and punchy, medium, or longer and detailed?"*
3. *"Do you write in first person (I built, I learned) or a more neutral/third-person style?"*
4. *"Are there words or phrases you actively dislike or want to avoid in your posts?"*
5. *"Do you use emojis? If yes, sparingly or freely?"*
6. *"How formal or informal are you? 1 = very casual, 5 = very professional"*
7. *"Do you typically end posts with a question, a statement, a CTA, or nothing?"*

Synthesize answers into a structured `voice.md`. Show it to the user for validation before saving.

---

### Step 3 — Audience (audience.md)

1. *"Who primarily reads your LinkedIn posts? Describe them — job title, industry, seniority."*
2. *"What problems or goals do they have that you speak to?"*
3. *"What language or framing resonates with them? (data, stories, frameworks, opinions?)"*
4. *"What do you want them to feel or do after reading one of your posts?"*

Synthesize into `audience.md`. Show for validation before saving.

---

### Step 4 — Rules (rules.md)

1. *"Are there any hard rules for this account? Things that must always or never appear?"*
   (e.g. no hashtags, always tag sources, never post on weekends, no self-promotion)
2. *"Is there anything LinkedIn-specific you've noticed works or doesn't work for this account?"*
3. *"Any topics that are off-limits for this profile?"*

Synthesize into `rules.md`. Show for validation before saving.

---

### Step 5 — Example Posts (examples/)

*"Do you have 3-5 LinkedIn posts you've written that you're happy with? Paste them one
by one and I'll save each as a separate file in examples/."*

If the user has no past posts (new account):
*"No posts yet — that's fine. Can you share 3-5 LinkedIn posts from someone else whose
writing style you want to emulate? I'll save them as reference examples and note they're
external references, not your own writing."*

Save each post as `post-01.md`, `post-02.md`, etc. Add a one-line header in each file:
```
source: [own / external — @handle or name]
date: YYYY-MM (approximate)
```

---

## 2. Completion

When all steps are done, show the user a summary:

```
Profile [name] is ready.

Files created:
✓ voice.md
✓ audience.md
✓ rules.md
✓ examples/ ([n] posts)

To write a post using this profile, just ask:
"Write a LinkedIn post about X" — and select [name] when prompted.
```

---

## 3. Update Existing Profile

If the user wants to update an existing profile (e.g. add new examples, refine voice):

1. Read all existing files in the profile folder
2. Ask what they want to change: voice, audience, rules, or examples
3. Show the current content of the relevant file
4. Collect the changes
5. Show the updated version for validation before saving
6. Write only the approved changes

Never overwrite the whole profile — edit surgically.
