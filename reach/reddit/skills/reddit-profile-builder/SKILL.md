---
name: reddit-profile-builder
description: >
  Set up, create, or build a Reddit account configuration for use with the reddit-post-writer
  skill. Use when the user asks to set up a Reddit profile, plan a Reddit strategy,
  configure subreddit targeting, or build a Reddit presence plan. Also triggers on:
  "set up my reddit", "reddit strategy", "which subreddits should I post in",
  "plan my reddit presence", "configure my reddit account".
---

# Reddit Profile Builder

Guides the user through creating a complete profile folder for a Reddit account.
Reddit profiles are different from other platforms — they require subreddit-level
documentation and a karma-building strategy, not just voice and audience notes.

---

## What a Complete Profile Folder Contains

```
profiles/[account-name]/
├── persona.md            ← account purpose, expertise areas, disclosure policy
├── subreddits.md         ← target subreddits with rules + current karma/history
├── voice-rules.md        ← how to sound like a community member, not a marketer
├── karma-strategy.md     ← current karma, building plan, posting rotation
└── examples/
    ├── post-1.md         ← past posts that performed well
    └── comment-1.md      ← past comments that built trust
```

---

## Step 1 — Account Purpose

Ask: *"What is this Reddit account for? What do you want to achieve — share expertise,
build a community, promote something, or participate in discussions?"*

This determines the karma strategy and subreddit selection.

Common purposes:
- **Expertise builder** — establish credibility in a technical/professional community
- **Community contributor** — participate genuinely in multiple communities
- **Soft promoter** — build trust before occasionally mentioning your work
- **Pure research** — understand what communities talk about, no posting

Write to `persona.md`.

---

## Step 2 — Disclosure Policy

Ask: *"Do you have any products, services, or content that you might mention on Reddit?
If so, what is your affiliation?"*

Reddit requires transparency. Establish the disclosure rule upfront:

- If they have a product/business → document the exact disclosure phrase to use
  Example: "I built this tool — disclosing I'm the creator"
- If they're posting as an employee → "I work at [company] — full disclosure"
- If purely for personal participation → note that clearly

Write disclosure policy to `persona.md`.

---

## Step 3 — Expertise Areas

Ask: *"What topics, skills, or experiences can you genuinely contribute to on Reddit?
What questions could you answer better than most people in these communities?"*

These become the foundation for comment strategy — the 90% of activity that builds karma.

Write to `persona.md` under "Expertise areas."

---

## Step 4 — Subreddit Mapping

Ask: *"What subreddits are relevant to your goals? List any you know of, and I'll help
build the full picture."*

For each subreddit, gather or research:
1. **Member count** (small subs are easier for new accounts)
2. **Self-promotion rules** (check sidebar/rules)
3. **Required post flair** (if any)
4. **Minimum karma/account age** requirements (many subs have these)
5. **Community vibe** — casual / expert / mixed / very strict moderation
6. **What performs well there** — ask the user or infer from community type

If the user isn't sure about subreddit rules, suggest they check the sidebar before posting.

Write a table to `subreddits.md`:

```markdown
## r/[subreddit-name]
Members: [count]
Self-promotion: [allowed / restricted / banned / allowed with disclosure]
Required flair: [yes: [flair name] / no]
Min account age: [none / 30 days / etc.]
Min karma: [none / 100 / 500 / etc.]
Community vibe: [casual / expert / strict]
What works: [case studies / questions / resources / tutorials]
Current status: [never posted / active / have karma / banned]
Notes: [anything subreddit-specific]
```

---

## Step 5 — Karma Strategy

Ask:
1. *"How old is this Reddit account, and what is your current karma (post + comment)?"*
2. *"Are you starting from zero, or do you have existing history?"*

Based on their answer, build a karma strategy:

**Starting from zero:**
- Week 1–2: Comment only. 5 substantive comments per day in target subreddits.
- Week 3: First text post — purely educational, zero promotional content.
- Week 4+: Establish regular cadence before any promotional mention.

**Existing account with karma:**
- Map which subreddits already have posting history
- Identify gaps where karma needs to be built before posting goals
- Set a realistic timeline for promotional post attempts

Write to `karma-strategy.md`.

---

## Step 6 — Voice Rules

Ask:
1. *"How do you naturally write when talking to a peer about something you know well?"*
2. *"What's the most important thing to avoid sounding like on Reddit?"*
3. *"Do you tend to be direct, or do you like building context before the main point?"*

Reddit voice rules are about sounding human, not about brand voice:
- No corporate language
- Contractions required (don't, won't, I've)
- Imperfect grammar is fine — it signals authenticity
- First person always
- Acknowledge uncertainty when you have it

Write to `voice-rules.md` with 5–10 specific rules, not abstract descriptions.

---

## Step 7 — Example Posts / Comments (Optional)

Ask: *"Do you have any past Reddit posts or comments that performed well?
Or any Reddit posts you admire for their community response?"*

If provided: extract what made them work — title structure, opening line, tone, level of
detail, how they handled the close.

---

## Step 8 — Confirm and Write

Present a summary:

```
ACCOUNT: [name]
PURPOSE: [one sentence]
DISCLOSURE: [exact disclosure phrase or "none required"]
EXPERTISE: [3–5 topic areas]
TARGET SUBREDDITS: [list with self-promo status per sub]
KARMA STATUS: [starting point + strategy summary]
VOICE: [key rules]
```

Ask: *"Does this look right before I write the files?"*

After confirmation, write all files to `reach/reddit/profiles/[account-name]/`.

---

## Output

```
Profile created: reach/reddit/profiles/[account-name]/
Files written:
  ✓ persona.md
  ✓ subreddits.md
  ✓ voice-rules.md
  ✓ karma-strategy.md
  [✓ examples/ — if provided]

Important: Update subreddits.md after every post with the result
(upvoted / downvoted / removed / banned). This is the most important
maintenance task for a Reddit profile.

The reddit-post-writer will now use this profile when you
specify "[account-name]" or when it's the only profile in the folder.
```
