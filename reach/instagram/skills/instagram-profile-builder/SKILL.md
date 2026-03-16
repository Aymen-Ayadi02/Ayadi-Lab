---
name: instagram-profile-builder
description: >
  Set up, create, or build an Instagram profile for use with the instagram-post-writer skill.
  Use when the user asks to create an Instagram profile, set up a new Instagram account
  configuration, or build an Instagram persona. Also triggers on: "set up my instagram",
  "create an instagram profile", "new instagram account setup", "build my instagram persona".
---

# Instagram Profile Builder

Guides the user through creating a complete profile folder for an Instagram account.
The output is a folder of documents that the instagram-post-writer skill loads at runtime.
One profile folder = one account. Multiple accounts = multiple profile folders.

---

## What a Complete Profile Folder Contains

```
profiles/[account-name]/
├── persona.md           ← who is posting, goals, tone rules
├── audience.md          ← who follows this account, what they respond to
├── content-pillars.md   ← the 3–5 topic areas this account covers
├── voice-rules.md       ← specific writing rules, dos and don'ts
├── hashtag-sets.md      ← hashtag groups per content pillar
└── examples/
    └── [past-caption-1.md, past-caption-2.md, ...]
```

All files are optional but the more complete the folder, the better the post-writer performs.
At minimum, `persona.md` and `content-pillars.md` are needed.

---

## Step 1 — Account Type

Ask: *"What type of account is this — personal, creator, or business?"*

| Type | Affects |
|------|---------|
| Personal | Casual tone, first-person, lifestyle/opinion content |
| Creator | Niche expertise, educational/entertaining, audience-first |
| Business | Brand voice, product/service context, conversion awareness |

---

## Step 2 — Core Purpose

Ask: *"What is this account for? What does it help people with or show them?"*

One sentence answer. This becomes the north star for all content decisions.

---

## Step 3 — Audience

Ask 3 questions:
1. *"Who is your ideal follower? (role, interests, age range, location if relevant)"*
2. *"What is their main pain point or aspiration that your account addresses?"*
3. *"What language do they use — formal, casual, technical, conversational?"*

Write these to `audience.md`.

---

## Step 4 — Content Pillars

Ask: *"What are the 3–5 core topics this account will cover?"*

For each pillar, ask: *"What does this account say about [pillar] that others don't?"*

Write to `content-pillars.md`. Format:
```
## Pillar 1: [Name]
What it covers: [description]
Unique angle: [what makes this account's take different]
Content types: [Reel / Carousel / Photo / Mix]
```

---

## Step 5 — Voice Rules

Ask:
1. *"Give me 3 words that describe how this account should sound"*
2. *"What's one thing this account should never sound like?"*
3. *"Does this account use emojis? If so, which ones and how sparingly?"*
4. *"Is the tone more educational, inspiring, entertaining, or a mix?"*
5. *"Any phrases, words, or patterns you want to avoid entirely?"*

Write specific, concrete rules to `voice-rules.md`. No abstractions like "authentic and engaging."

---

## Step 6 — Hashtag Sets

Ask: *"For each content pillar, do you have any hashtags you already use or want to target?"*

If they provide examples, build sets around those.
If not, generate 5 hashtags per pillar using the format:
- 1 broad (1M+ posts)
- 2 mid-range (100k–500k)
- 2 niche (10k–100k)

Write to `hashtag-sets.md` organized by pillar.

---

## Step 7 — Example Captions (Optional but Powerful)

Ask: *"Do you have 2–5 past captions from this account (or an account you want to sound like)?
Paste them here and I'll extract the voice patterns."*

If they provide examples:
- Identify sentence length patterns
- Note vocabulary choices
- Flag recurring structures (how they open, how they close)
- Document what makes them feel distinct

Write extracted patterns to `voice-rules.md` under "Observed Patterns."
Save raw examples to `examples/` folder.

---

## Step 8 — Confirm and Write

Present a summary of everything gathered:

```
ACCOUNT: [name]
TYPE: [personal / creator / business]
PURPOSE: [one sentence]
AUDIENCE: [who, their pain/aspiration, their language]
PILLARS: [list]
VOICE: [3 words + key rules]
HASHTAGS: [sets per pillar]
```

Ask: *"Does this look right? Anything to adjust before I write the files?"*

After confirmation, write all profile files to `reach/instagram/profiles/[account-name]/`.

---

## Output

Tell the user exactly what was created:

```
Profile created: reach/instagram/profiles/[account-name]/
Files written:
  ✓ persona.md
  ✓ audience.md
  ✓ content-pillars.md
  ✓ voice-rules.md
  ✓ hashtag-sets.md
  [✓ examples/ — if provided]

The instagram-post-writer will now use this profile automatically when you
specify "[account-name]" or when it's the only profile in the folder.
```
