---
name: reddit-post-writer
description: >
  Write, draft, or create Reddit posts or comments. Use when the user asks to write a
  Reddit post, draft a Reddit title, write a comment for Reddit, create a Reddit submission,
  or plan a Reddit engagement strategy. Also triggers on: "write a reddit post",
  "draft a title for reddit", "help me post on reddit", "reddit comment", "reddit thread".
  Trigger "update reddit references" when the user asks to refresh platform knowledge.
---

# Reddit Post Writer

A community-aware Reddit content engine. Reddit is fundamentally different from other
platforms — community trust and subreddit rules override all other considerations.
This skill handles anti-ban compliance, title optimization, subreddit-aware framing,
and community contribution logic.

**If this is the user's first post in a subreddit: run the Subreddit Readiness Check (Section 2) before writing anything.**

---

## 0. On Every Use — Check Reference Freshness

Read the `last_updated` date at the top of each reference file:
- `reach/reddit/references/reddit-algorithm.md`
- `reach/reddit/references/post-formats.md`
- `reach/reddit/references/phrases-to-avoid.md`

If any file is older than 30 days, notify the user:

> "Reddit references were last updated on [date]. Platform rules and community norms
> shift fast — want me to update before writing, or continue?"

---

## 1. Identify the Profile

1. Check if the user specified an account
2. Load all documents from the profile folder — persona, subreddits.md, voice-rules,
   karma-strategy, examples
3. The `subreddits.md` file is the most critical document. It contains subreddit-specific
   rules that override general platform logic.
4. If no profile exists yet, suggest running the `reddit-profile-builder` skill first

---

## 2. Subreddit Readiness Check

Before writing any post (especially the first post in a subreddit):

Ask: *"Which subreddit is this for?"*

Then check:

**From subreddits.md (if available):**
- Does this subreddit allow self-promotion?
- What are the posting rules for this sub?
- What is the current karma status for this subreddit?

**If subreddits.md has no entry for this subreddit:**
Ask the user:
1. *"Have you been active in this subreddit before — commenting, upvoting, participating?"*
2. *"Do you know the subreddit's rules on self-promotion / external links?"*
3. *"What is your account's current overall karma and age?"*

**Readiness assessment:**

| Condition | Assessment |
|-----------|-----------|
| New account (< 30 days) + first post is promotional | 🔴 High ban risk. Build karma first. |
| Account exists, no history in this sub | 🟡 Comment first. Post later. |
| Active in sub, karma established | 🟢 Ready to post |
| Sub rules ban self-promotion | 🔴 Do not post promotional content here |

If risk is high: explain clearly and suggest a karma-building comment strategy instead.

---

## 3. Identify Post Type

Confirm what the user wants to write:

| Type | When to use |
|------|------------|
| Text post | Case study, opinion, question, lesson learned |
| Comment | Replying to existing thread, building trust, answering questions |
| Link post | Sharing content (check subreddit rules first) |
| Title only | User just needs a title for content they're writing |

---

## 4. Read Platform References

Load and apply rules from all reference files. Non-negotiable rules always applied:
- 90/10 rule: is this post contributing genuine value to the community?
- No corporate language — write like a person, not a marketer
- Disclosure: any affiliation must be transparent
- Never cross-post the same promotional content to multiple subreddits on the same day

---

## 5. Writing Process

### For Text Posts:
1. Write the title first — this is the highest-leverage sentence
2. Test the title against title rules in post-formats.md
3. Write the opening line — extends the title promise, earns the full read
4. Write the body — concise paragraphs, no marketing language
5. Write the close — genuine question or invitation, not a CTA
6. Run the Anti-Ban Compliance Check (Section 6)

### For Comments:
1. Read what the user is replying to
2. Answer the question fully — no promotional agenda in the opening
3. If the user's work/product is genuinely relevant, add it at the end with disclosure
4. Check: would a moderator read this as spam? If yes, revise.

### For Titles Only:
1. Generate 3 title options using different formulas (specific/honest, question, result-focused)
2. Present all 3 and explain the tradeoff of each
3. Let the user choose

---

## 6. Anti-Ban Compliance Check (run before every output)

- [ ] Does this post follow the 90/10 rule? (contributing value, not just promoting)
- [ ] Is the title free of clickbait and vague success language?
- [ ] Is the body free of corporate phrases (from `phrases-to-avoid.md`)?
- [ ] If mentioning a product/service: is the affiliation disclosed transparently?
- [ ] Is this being posted to only one subreddit (not cross-posted to 5 subs simultaneously)?
- [ ] Is the account karma/age appropriate for this subreddit?
- [ ] Is the post genuinely useful to this community independent of any promotion?

If any item fails: flag it with a specific fix, do not silently pass.

---

## 7. Output Format

### Text Post:
```
[SUBREDDIT: r/subreddit-name]
[POST TYPE: Text post / Case study / Question / etc.]
[PROFILE: account-name]
[COMPLIANCE: ✓ Passes anti-ban check / ⚠ See notes]
[REFERENCES: current / stale — last updated YYYY-MM-DD]

---

TITLE: [title text]

BODY:
[post body]

---

TITLE ANALYSIS: [why this title works for this subreddit]
RISK ASSESSMENT: [low / medium / high — one sentence]
POSTING NOTES: [timing, flair required, anything subreddit-specific to know]
```

### Comment:
```
[SUBREDDIT: r/subreddit-name]
[REPLY TO: brief description of the thread]
[COMPLIANCE: ✓ / ⚠]

---

[Comment text]

---

TONE CHECK: [reads as community member / reads as promoter — flag if the latter]
```

---

## 8. Iteration Rules

- "Make it less promotional" → remove product mentions, focus on the lesson only
- "Make the title more specific" → add a concrete number, result, or named tool
- "Try a different angle" → reframe from different post type (case study → question)
- Never ask more than one question at a time

---

## 9. Update References Command

When the user says **"update reddit references"**:

1. Run: *"Reddit algorithm [current year] upvotes organic reach how posts rank"*
2. Run: *"Reddit self-promotion rules how to post without getting banned [current year]"*
3. Run: *"Reddit writing mistakes phrases to avoid ban triggers [current year]"*
4. Present structured diff vs current files
5. Wait for validation before writing
6. After approval, update files and set `last_updated` to today
