# reach

Platform-aware content writing skills for LinkedIn and beyond.

Each platform has its own plugin with a writing skill (the engine) and profiles (the fuel).
The skills encode platform logic. The profiles encode voice, audience, and rules per account.
One skill can power multiple accounts — swap the profile, keep the engine.

---

## Platforms

### [LinkedIn](./linkedin/)
Two skills:
- **linkedin-profile-builder** — set up a new account profile through a guided conversation
- **linkedin-post-writer** — write posts using a profile + live platform references

### [Instagram](./instagram/)
Two skills:
- **instagram-profile-builder** — set up account persona, content pillars, hashtag sets, voice rules
- **instagram-post-writer** — write Reel captions, carousel copy, and feed photo captions; format-aware, save/send optimized

### [Facebook](./facebook/)
Two skills:
- **facebook-profile-builder** — configure personal profiles, business pages, and Group personas
- **facebook-post-writer** — surface-aware writing (profile vs page vs group); first-sentence optimized, engagement-bait-free

### [Reddit](./reddit/)
Two skills:
- **reddit-profile-builder** — map target subreddits with rules, build karma strategy, set disclosure policy
- **reddit-post-writer** — community-first writing with built-in anti-ban compliance check, title optimization, and 90/10 rule enforcement

---

## How It Works

Every platform plugin is built the same way:

- **Engine (skills)** — platform logic, algorithm knowledge, format templates, quality checks
- **Fuel (profiles)** — voice, audience, rules per account. Swap the profile, keep the engine.
- **References** — web-sourced, dated, self-notifying when stale. Update on command.

One skill can power multiple accounts. Each account gets its own profile folder.

---

## Roadmap

- [ ] X (Twitter)
- [ ] MCP integrations for direct publishing
- [ ] Content generation agents per platform
