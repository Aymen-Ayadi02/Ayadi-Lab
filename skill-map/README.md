# skill-map

A Claude Code plugin that maintains a **living, objective profile of your skills** — tracking knowledge, experience, and evidence across every domain you work in.

It runs silently in the background of every conversation, observing real behavioral signals, and only surfaces when you call it.

---

## What it does

- **Tracks three dimensions per skill:** Knowledge (can you explain it?), Experience (have you applied it?), Evidence (do you have results to show?)
- **Assesses passively and actively:** Layer 1 runs silently always. Layer 2 micro-assesses new skills as they appear. Layer 3 deep-assesses on command.
- **Decays honestly:** Skills you haven't touched in 30–90 days drop in confidence — not in grade. It tracks what you actually know vs. what you knew.
- **Never cheerleads:** Grades are earned from demonstrated behavior, not self-reporting.
- **You control all writes:** Nothing is committed to your profile without your approval via `sync profile`.

---

## Installation

### Via Claude Code plugin marketplace

```bash
/plugin install skill-map@ayadi-lab
```

> Not on the marketplace yet — manual install below.

### Manual install

1. Copy the `skill-map/` folder into your Claude plugins directory:
   - **macOS/Linux:** `~/.claude/plugins/local/`
   - **Windows:** `C:\Users\[you]\.claude\plugins\local\`

2. Register it by adding to `~/.claude/plugins/installed_plugins.json`:

```json
{
  "skill-map@local": [
    {
      "scope": "user",
      "installPath": "/path/to/skill-map",
      "version": "1.0.0"
    }
  ]
}
```

3. Start a new Claude Code session — the skill activates automatically.

---

## Setup

### Option A — Let Claude build your profile from scratch

On first use with no profile, Claude will ask for your resume or background and bootstrap your profile through a guided session.

### Option B — Use the template

Copy `profile-template.md`, fill in your name and initial skills, then share the path with Claude:

> "My profile is at `/path/to/my-profile.md`"

Claude will read it, remember the path, and auto-load it in future sessions.

---

## Commands

| Command | What it does |
|---------|-------------|
| `sync profile` | Review pending changes, approve or reject each, write updated profile |
| `show my profile` | Display full skill tree with scores, confidence, decay flags |
| `assess me on [skill]` | Run a deep Layer 3 assessment on a specific skill |
| `update my profile` | Run Layer 3 across multiple skills |
| `what are my gaps` | Surface low scores, decayed skills, high-priority unknowns |
| `refresh coverage [domain]` | Web search → update landscape % and known_unknowns |
| `override [skill] to [score]` | Manually set a grade (large jumps require a verification exam) |

---

## How assessment works

### Three layers, always running

**Layer 1 — Passive observer**
Watches every conversation silently. Flags signals (±0.5 max). Never interrupts.

**Layer 2 — Micro-assessment**
Triggers when a new skill appears or a decayed skill re-surfaces. Runs 2–4 adaptive questions at the end of the conversation.

**Layer 3 — Deep assessment**
Triggered by command. 5–15 minute structured session across all three axes (K, X, E). Most trusted source of truth.

### The +6 exam gate
Any self-reported grade jump of 6+ points total (K+X+E) requires a 15-minute Layer 3 exam before it's written. Prevents grade inflation.

### Decay
Skills not seen in 30+ days drop in *confidence*, not grade. After 90 days, the grade is frozen and can't be used in recommendations until reassessed.

---

## File structure

```
skill-map/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
├── skills/
│   └── skill-map/
│       └── SKILL.md         # Core skill logic
├── profile-template.md      # Blank profile to get started
└── README.md
```

---

## Philosophy

Most "skill tracking" tools are self-reported checklists. This is different:

- **Evidence-based** — what you demonstrate in real work outweighs what you claim
- **Separation of capability and coverage** — being great at 3 things in a domain is different from knowing the whole domain
- **Honest decay** — skills you haven't used recently are marked uncertain, not deleted
- **User-controlled commits** — you see every proposed change before it's written

---

Built by [Aymen Ayadi](https://github.com/Aymen-Ayadi02) · Part of [Ayadi-Lab](https://github.com/Aymen-Ayadi02/Ayadi-Lab)