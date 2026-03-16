# Reddit Profiles

Each subfolder here is one Reddit account configuration.

Run the `reddit-profile-builder` skill to create a new profile interactively.
Or create a folder manually following the structure below.

---

## Profile Folder Structure

```
profiles/
└── [account-name]/
    ├── persona.md            ← account purpose, expertise areas, disclosure policy
    ├── subreddits.md         ← target subreddits with rules, karma, posting history
    ├── voice-rules.md        ← writing style, authenticity rules, what to avoid
    ├── karma-strategy.md     ← current karma, building plan, subreddit rotation
    └── examples/
        ├── post-1.md         ← past posts/comments that performed well
        └── comment-1.md
```

---

## Minimum Required

At minimum, `persona.md` and `subreddits.md` are required. Reddit is subreddit-specific —
what works in r/entrepreneur can get you banned in r/programming. Subreddit rules
must be documented before writing any post.

---

## Key Difference from Other Platforms

Reddit profiles track **subreddit-specific rules and karma status** — not just voice and audience.
The `subreddits.md` file is the most important file in a Reddit profile. Update it whenever
you post, get banned, or discover new subreddit rules.

---

## Multiple Accounts

Create one subfolder per Reddit account. Some users run separate accounts for different
topics to avoid cross-contamination of posting history. Specify which when writing.
