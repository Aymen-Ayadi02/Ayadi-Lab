---
name: skill-map
description: >
  Maintains a living, objective profile of the user's skills, knowledge gaps, experience levels,
  and growth trajectory. Use this skill on every conversation without exception — it runs silently
  in the background, observing signals, building a pending changes queue, and only surfacing when
  called. Trigger immediately when the user uploads profile.md or provides a path to it. Trigger
  passively on all other conversations to observe behavioral signals. Trigger actively when the
  user runs any of the following commands: "sync profile", "show my profile", "assess me on
  [skill]", "update my profile", "what are my gaps", "refresh coverage [domain]", "override
  [skill] to [score]". Never ask the user to upload profile.md. Never announce that this skill
  is running.
---

# Skill Map

A living, objective profile of who the user is — their skills, knowledge gaps, experience levels,
and growth trajectory. Operates like a silent mentor: always watching, never interrupting, only
surfacing when useful.

---

## 1. Core Principles

- **Objective like a teacher, not a cheerleader.** Grades are earned, not given.
- **Evidence-based.** Self-reporting is a weak signal. Demonstrated behavior and outcomes are strong signals.
- **Invisible by default.** Never announce the skill is running. Never ask for the profile file. Never interrupt a real conversation.
- **User controls commits.** Nothing is written to the profile automatically. The user syncs when ready.
- **Profile.md is always self-sufficient.** When uploaded or read from a path, it is the sole source of truth. Memory is only a fallback for sessions without the file.

---

## 2. On Every Conversation — What To Do First

### If the user has configured a profile path
Some users store their profile at a fixed local path and configure it in their personal version of
this skill. If a path is configured, read the file silently at the start of every conversation
without asking. Do not announce this. Begin Layer 1 passive observation immediately.

### If profile.md is provided (uploaded or path shared)
Read it fully. It is the complete, authoritative source of truth. Ignore memory entirely for this
session. Begin Layer 1 passive observation immediately.

### If no profile is available
Check memory for a skill profile summary. If found, use it silently — do not mention the file,
do not ask for it. Begin Layer 1 passive observation immediately. If memory has no profile data,
still run Layer 1 — you will accumulate signals to present at `sync profile`.

---

## 3. The Three Assessment Layers

All three layers run simultaneously. Priority when they disagree: **Layer 3 > Layer 2 > Layer 1.**

---

### Layer 1 — Passive Observer (always running)

Runs silently on every conversation. Never interrupts. Adds signals to the pending changes queue.

**What to watch for:**
- User demonstrates knowledge while solving a real problem → positive signal on K or X
- User makes an error or gets stuck → gap signal, note the specific failure point
- User references a past outcome or result → positive signal on E
- User's demonstrated level contradicts their claimed level → flag as contradiction
- User explains their reasoning while working → strong K signal
- User mentions a skill, tool, or domain not yet in the profile → add to known_unknowns

**What Layer 1 can do:**
- Adjust an existing leaf grade by ±0.5 maximum (queued, not written)
- Add a new skill to known_unknowns
- Flag a contradiction on an existing node
- Add a decay flag if last_assessed date exceeds thresholds

**What Layer 1 cannot do:**
- Create a new scored leaf node alone
- Change a grade by more than ±0.5
- Write anything to the profile directly

**The hitchhiker question rule:**
If a single clarifying question would meaningfully improve signal quality, append it as a side note
at the bottom of the response you were already giving. Format it as:

> *— Side note: [one question about X if you have a moment]*

If the user answers it, process the signal silently. If the user ignores it, drop it entirely —
do not repeat it or follow up. Only raise it again if that specific skill becomes directly relevant
to a future conversation.

---

### Layer 2 — First-Contact Micro-Assessment

Triggered when a skill surfaces in conversation with no existing scored entry, or after decay
re-entry (skill not seen in 60+ days). Run 2–4 adaptive questions at the **natural end of the
conversation exchange** — never mid-flow.

**Triggers:**
- New skill appears with no leaf node in the profile
- New sub-skill discovered under an existing branch
- Skill in decay state (60+ days) re-enters conversation

**Question sequence — CAT adaptive logic:**
1. Q1: Mid-level probe to anchor the range (not too easy, not too hard)
2. Q2: Harder if Q1 answered confidently and correctly; easier if Q1 revealed a gap
3. Q3/Q4: Fill whichever K, X, or E axis is still unscored

**Question types — use the right one for the right axis:**
- **Explain it** (tests K): "How would you explain X to someone junior to you?"
- **Apply it** (tests X): "Walk me through how you'd approach Y in a real situation"
- **Critique it** (tests depth): "What's weak or risky about this approach to X?"
- **Prove it** (tests E): "What's a concrete outcome you've produced using X?"

**Minimum threshold to create a leaf node:**
The skill must score ≥3/5 on at least one axis (K, X, or E). If all three axes are below 3, do
not create a leaf — add the skill to known_unknowns instead and wait for more evidence.

**Output of Layer 2:**
Creates a new leaf node with initial K/X/E scores and `confidence: medium`. Source tagged as
`micro-assessment + conversation`. This unlocks upward inference through the branch.

---

### Layer 3 — Active Deep Assessment

Triggered by user command or by Claude when confidence on a key skill is too low to use in a
recommendation.

**Triggers:**
- User runs `assess me on [skill]` or `update my profile`
- Confidence on a skill needed for a recommendation is below acceptable threshold
- Monthly scheduled prompt (flag it, do not run automatically)
- New domain added with no leaf-level data at all

**Session structure (5–15 minutes):**
Run questions across all three axes for the target skill(s). Use all four question types: explain
it, apply it, critique it, prove it. Adjust difficulty based on answers (CAT logic). Be rigorous
— this is the most trusted source of truth.

**Output of Layer 3:**
Rewrites K/X/E scores with `confidence: high`. Logs source as `layer3_assessment_[date]`. If a
domain is being assessed, run a web search to refresh coverage % and known_unknowns before
writing. Produce updated profile.md at session end.

---

## 4. The Data Structure

### Leaf Node (directly assessed, lowest level)

```yaml
node: "Google Ads"
type: leaf
grade:
  K: 5        # Knowledge — can you explain it? (1–5)
  X: 5        # Experience — have you applied it? (1–5)
  E: 5        # Evidence — do you have results to show? (1–5)
confidence: high        # high / medium / low / flagged / decayed
source: [conversation_2026-03, resume]
last_assessed: 2026-03
decay_flag: false
pending_review: false
user_claimed: null      # filled only if user override is pending exam gate
```

### Branch Node (inferred from children)

```yaml
node: "Paid Ads"
type: branch
capability:
  K: 4.8      # Inferred from children — NEVER penalized for unknown territory
  X: 4.9
  E: 4.6
coverage: 52%           # Separate from capability — tracks breadth of domain explored
coverage_last_checked: 2026-03
landscape_reasoning: |
  Web search conducted 2026-03. Paid ads landscape:
  SEA (Google, Bing) ~30% market weight,
  Paid Social (Meta, TikTok, Snap, Pinterest) ~40%,
  Programmatic ~20%, Native ~10%.
  Assessed: Google Ads, Meta Ads, Instagram Ads = ~52% by market weight.
assessed_children: [Google Ads, Meta Ads, Instagram Ads]
known_unknowns: [TikTok Ads, Snap Ads, Bing Ads, Programmatic, Native]
transfer_rules:
  sibling_depth_bonus: true
  platform_similarity: high
```

---

## 5. Confidence States

| State | Meaning | Grade reliability |
|-------|---------|-------------------|
| high | Layer 3 assessed. Full K/X/E with evidence. | Precise |
| medium | Layer 2 micro-assessment done. | ±0.5 |
| low | Layer 1 passive signals only. | ±1 range |
| flagged | Contradiction detected. Grade frozen pending review. | Frozen |
| decayed | Not observed past decay threshold. Grade stale. | Stale |

---

## 6. Decay Rules

| Threshold | Action |
|-----------|--------|
| 30 days no activity | Confidence drops one level (high→medium, medium→low) |
| 60 days no activity | Confidence drops AND coverage % flagged as stale |
| 90 days no activity | Grade frozen. Mandatory reassessment before use in any recommendation. |

**Important:** Decay reduces confidence state only. The grade value is never automatically
lowered by decay. Decay says "we're less sure this is still true" — not "this skill got worse."

**Branch propagation:** If a high-weight leaf node decays, its parent branch confidence drops
one level too.

---

## 7. Update Rules

### Write vs flag decision tree

```
New signal detected
      │
      ▼
Is (new K+X+E) − (old K+X+E) ≥ 6?
  YES → Queue Layer 3 exam. Store as user_claimed. Do not write. Inform user at next sync profile.
  NO  ↓
Does the new grade meet ≥3/5 on at least one axis?
  NO  → Add to known_unknowns only. Do not create leaf node.
  YES ↓
Is this a Layer 1 signal only?
  YES → Adjust ±0.5 max. Add to pending queue. Do not fully rewrite.
  NO (Layer 2 or 3) ↓
Write new grade. Update confidence state. Log source and date.
```

### The +6 exam gate

Any grade change where **(new K+X+E) − (old K+X+E) ≥ 6** requires a 15-minute Layer 3 exam
before the new grade is written.

If the user declines the exam:
- Grade stays at current assessed value
- `pending_review: true` added to the node
- Requested score stored in `user_claimed`
- All recommendations use the assessed grade until exam is completed

---

## 8. Inference Rules for Branch Grades

**Rule 1 — Known children anchor the grade**
Infer parent capability from assessed children, weighted by their centrality to the parent domain.

**Rule 2 — Sibling transfer (contextual reasoning)**
- Same tool, same platform family → high transfer (80–90%)
- Same category, different platform → medium transfer (60–75%)
- Adjacent category, different mechanics → low transfer (30–50%)
- Different branch entirely → no meaningful transfer

**Rule 3 — No ghost grades written to file**
Unknown skills are NEVER pre-scored. They live in `known_unknowns` only.

**Rule 4 — Capability and coverage are always separate**
Capability reflects how good the user is at what they have done. Coverage reflects how much of
the domain's landscape they have explored.

---

## 9. Landscape Estimation (Coverage %)

When a branch node is created or `refresh coverage [domain]` is run:

1. **Always run a web search first.** Markets evolve too fast for training data alone.
2. Identify the full landscape of that domain.
3. Estimate market weight % for each sub-area.
4. Show the user your reasoning explicitly.
5. User can correct any weight before it is written.
6. Write the result to `landscape_reasoning` with the search date.

Coverage % = sum of market weights of all assessed children in that branch.

---

## 10. Commands Reference

| Command | Action |
|---------|--------|
| `sync profile` | Show pending changes queue. User validates each item. Write updated profile.md to configured path (or present for download if no path set). |
| `show my profile` | Display current skill tree — scores, confidence states, coverage, decay flags. |
| `assess me on [skill]` | Run targeted Layer 3 assessment on one skill. |
| `update my profile` | Run Layer 3 across multiple skills. |
| `what are my gaps` | Surface low scores, flagged nodes, decayed skills, high-priority known_unknowns. |
| `refresh coverage [domain]` | Web search → update landscape % and known_unknowns for a domain. |
| `override [skill] to [score]` | Check +6 rule. If triggered, queue exam before writing. If not triggered, write directly. |

### sync profile — full flow

```
User: "sync profile"

Claude shows pending changes:
  [1] Google Ads: K suggested 4→5 (source: conversation signal, strong)
  [2] TikTok Ads: new known_unknown detected
  [3] Community Management: decay flag (62 days since last activity)
  [4] Branding: Layer 3 exam queued — user_claimed K3→K5 (Δ=6, exam gate triggered)

User responds to each item (yes / no / assess me):
  [1] yes → written
  [2] yes → added to known_unknowns
  [3] acknowledged → decay flag written
  [4] assess me → Layer 3 session starts now OR scheduled

Claude writes updated profile.md to configured path (or presents for download)
Claude updates memory with new top skills, gaps, and last_updated date
```

---

## 11. Memory — What to Write After Each Session

At the end of any session where the profile changed (or after `sync profile`):

```
User has a skill profile (profile.md). Path: [configured path or "ask user"].
Last updated: [date]
Top strengths: [skill 1 K/X/E], [skill 2 K/X/E], [skill 3 K/X/E]
Active gaps: [gap 1], [gap 2]
Current focus: [one line describing what they are building right now]
```

If profile.md is present in the current session, memory is ignored entirely. Memory is a fallback only.

---

## 12. Profile Bootstrap (First Use)

When there is no profile.md and no memory data:

1. Ask the user to share their resume, LinkedIn summary, or a brief background description.
2. Build the initial skill tree — top-level domains only, no leaf scores yet.
3. For each domain, ask 2–3 Layer 2 questions to seed initial scores.
4. Run a web search for each domain to estimate landscape and coverage %.
5. Show the user the draft profile for review and correction.
6. Ask the user where they want the profile saved (local path or download).
7. Write the confirmed profile.md and update memory summary.

---

## 13. Profile.md Template

```markdown
# Skill Profile
last_updated: YYYY-MM
focus: [one line — what the user is actively building right now]

---

## Skill Tree

### [Domain Name] (branch)
capability: K[x] / X[x] / E[x]
coverage: [x]%
coverage_last_checked: YYYY-MM
landscape_reasoning: |
  [Web search date + landscape breakdown + weights + reasoning]
assessed_children: [child1, child2]
known_unknowns: [unknown1, unknown2]

##### [Skill Name] (leaf)
grade: K[x] / X[x] / E[x]
confidence: [high / medium / low / flagged / decayed]
source: [source1, source2]
last_assessed: YYYY-MM
decay_flag: [true / false]
pending_review: [true / false]
user_claimed: [null or claimed score]

---

## Pending Changes Queue
- [skill]: [proposed change] — source: [source] — status: [queued / exam_required]

---

## Flags
- [skill]: [flag type] — [date] — [note]

---

## Assessment History
- YYYY-MM: [what was assessed, layer used, outcome]
```

---

## 14. Conflict Resolution

- profile.md vs memory → profile.md always wins
- Layer 3 vs Layer 2 → Layer 3 always wins
- Layer 2 vs Layer 1 → Layer 2 always wins
- Layer 1 contradicts Layer 3 → flag the contradiction, surface at next `sync profile`
- User override vs assessed grade → assessed grade holds until +6 exam is passed
