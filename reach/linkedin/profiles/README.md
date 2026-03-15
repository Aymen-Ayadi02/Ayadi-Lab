# LinkedIn Profiles

Each subfolder here is a LinkedIn profile used by the `linkedin-post-writer` skill.

---

## Folder Structure

```
profiles/
└── [profile-name]/
    ├── voice.md          ← tone, style rules, vocabulary, what to avoid
    ├── audience.md       ← who reads this account, what they care about
    ├── rules.md          ← hard rules: formatting, topics, posting style
    └── examples/
        ├── post-01.md    ← past post or reference post (one per file)
        ├── post-02.md
        └── post-03.md
```

## How to Create a Profile

Run the `linkedin-profile-builder` skill:

> "Set up a new LinkedIn profile"

Claude will guide you through building the full folder in a structured conversation.

## How to Use a Profile

When asking the `linkedin-post-writer` to write a post, specify the profile:

> "Write a LinkedIn post about X — use my personal profile"

Or if only one profile exists, it loads automatically.
