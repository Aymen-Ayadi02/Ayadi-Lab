---
name: facebook-profile-builder
description: >
  Set up, create, or build a Facebook profile configuration for use with the
  facebook-post-writer skill. Use when the user asks to create a Facebook profile,
  set up a Facebook page configuration, or configure a Group posting persona.
  Also triggers on: "set up my facebook", "create a facebook profile",
  "new facebook page setup", "configure my facebook account".
---

# Facebook Profile Builder

Guides the user through creating a complete profile folder for a Facebook account,
business page, or Group presence. The output is a folder of documents that the
facebook-post-writer skill loads at runtime.

---

## What a Complete Profile Folder Contains

```
profiles/[account-name]/
├── persona.md            ← surface type, purpose, posting goals
├── audience.md           ← who follows/members, interests, language style
├── content-pillars.md    ← 3–5 topic areas with approach per pillar
├── voice-rules.md        ← tone rules, first-sentence patterns, dos and don'ts
├── groups.md             ← active Groups with rules and posting approach per group
└── examples/
    └── [past-post-1.md, past-post-2.md, ...]
```

---

## Step 1 — Surface Type

Ask: *"Are you setting this up for a personal profile, a business page, or a Facebook Group?"*

This is the most important question. It changes everything:

| Surface | Organic reach | Tone | Primary goal |
|---------|-------------|------|-------------|
| Personal profile | Higher | Conversational, personal | Connection, community |
| Business page | ~1.65% | Brand voice, value-first | Awareness, trust |
| Group | Highest | Peer, contribution-first | Community, discussion |

If the answer is "page" — ask if they also want to document any Groups they're active in
(Groups are often higher ROI than the page itself).

---

## Step 2 — Account Purpose

Ask: *"What is this account/page for? What does it help people with or represent?"*

One sentence. This becomes the filter for all content decisions.

---

## Step 3 — Audience

Ask 3 questions:
1. *"Who is your audience — their role, age range, interests?"*
2. *"What brings them to Facebook specifically — community, content, updates?"*
3. *"What tone do they respond to — formal, casual, expert, peer?"*

Write to `audience.md`.

---

## Step 4 — Content Pillars

Ask: *"What are the 3–5 topics this account will cover?"*

For each pillar:
- What is the content approach (educational, opinion, behind-the-scenes, discussion)?
- Is this more text-post, video, or photo content?
- What's the unique angle vs. generic content on this topic?

Write to `content-pillars.md`.

---

## Step 5 — Voice Rules

Ask:
1. *"How should this account sound? Give me 3 words."*
2. *"What phrases or tones should it never use?"*
3. *"Does this account speak in first person or as a brand ('we')?"*
4. *"How does it handle comments — does it reply to everything, or selectively?"*

Write concrete rules to `voice-rules.md`. Include first-sentence patterns that match
the voice (key for Facebook where first sentence determines read rate).

---

## Step 6 — Groups (If Applicable)

If the user is active in any Facebook Groups relevant to this account:

Ask: *"List the Groups you post in or plan to post in. For each, do you know their rules
around self-promotion?"*

For each group, document:
- Group name and approximate member count
- Self-promotion rules (allowed / restricted / banned)
- Tone of the group (casual / expert / mixed)
- What performs well there (questions / resources / personal stories)

Write to `groups.md`.

---

## Step 7 — Example Posts (Optional)

Ask: *"Do you have 2–5 past Facebook posts from this account (or one you want to sound like)?
Paste them and I'll extract the voice patterns."*

If provided:
- Identify sentence length, vocabulary, opening patterns, CTA style
- Note what worked (engagement) if they mention it
- Write extracted patterns to `voice-rules.md` under "Observed Patterns"
- Save raw examples to `examples/`

---

## Step 8 — Confirm and Write

Present a summary:

```
ACCOUNT: [name]
SURFACE: [personal / page / group]
PURPOSE: [one sentence]
AUDIENCE: [who, what brings them, their tone]
PILLARS: [list]
VOICE: [3 words + key rules]
GROUPS: [list, if applicable]
```

Ask: *"Does this look right before I write the files?"*

After confirmation, write all files to `reach/facebook/profiles/[account-name]/`.

---

## Output

```
Profile created: reach/facebook/profiles/[account-name]/
Files written:
  ✓ persona.md
  ✓ audience.md
  ✓ content-pillars.md
  ✓ voice-rules.md
  [✓ groups.md — if applicable]
  [✓ examples/ — if provided]

The facebook-post-writer will now use this profile when you
specify "[account-name]" or when it's the only profile in the folder.
```
