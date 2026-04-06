# Cowork Superpowers — A Claude Code Plugin Equivalent for Cowork

> *"The best way to build software with an AI is to give the AI a disciplined methodology — and then enforce it rigorously. Plans before code. Tests before implementation. Review before shipping. State that survives the session."*

---

## The Problem

Here's something frustrating that every Cowork power user hits eventually.

You ask Claude to build a multi-feature app. It writes a lot of code, it all looks reasonable, and then the session ends. Next time you open Cowork, Claude has no memory of what was built, what was tested, or what comes next. You paste in the code, Claude re-reads it, maybe misses a detail, and you spend 20 minutes re-establishing context before any new work gets done.

Worse: without a plan, Claude jumps to writing code before the scope is clear. Without tests, bugs hide until they're expensive. Without review, subtle errors — a wrong date anchor, a silent exception, a spec violation — ship undetected.

The [obra/superpowers](https://github.com/Dhravya/superpowers-toolkit) plugin for Claude Code solved all of this for command-line users: enforced TDD, parallel code review agents, structured planning, git-backed state. But it's a Claude Code plugin — it doesn't exist in Cowork.

This skill is the Cowork equivalent. It brings the same four disciplines to the Cowork desktop environment, replacing GitHub with KnowledgeBank as the persistence layer.

---

## The Core Idea (Karpathy's Wiki Brain, Applied to App Dev)

Andrej Karpathy described his "second brain" as a collection of markdown files that compound in value over time — a wiki that grows smarter with every entry, and that can be fed directly to an LLM as working memory.

The insight this skill builds on: **KnowledgeBank is not just a knowledge store — it's a software project state machine.**

Every session, Claude reads the KnowledgeBank `AppDev/` folder before writing a line of code. It knows:

- What the app is supposed to do (spec)
- Which features are planned, in progress, or complete (feature registry)
- What the tests say (test log)
- What the code looks like right now (code snapshots)
- Where the last session ended (ProjectIndex status)

The bash sandbox in Cowork is ephemeral — it disappears between sessions. KnowledgeBank does not. That asymmetry is the whole trick: **save every green state to KnowledgeBank immediately**, and the next session can restore and continue with zero ramp-up time.

```
Session 1                    Session 2                    Session 3
─────────────────────        ─────────────────────        ─────────────────────
Brainstorm → Plan            Read ProjectIndex            Read ProjectIndex
     ↓                            ↓                            ↓
  Write tests             Resume from last task         Review complete
     ↓                            ↓                            ↓
  RED → GREEN              RED → GREEN × 3               SHIP deliverable
     ↓                            ↓                            ↓
  Save to KB ←──────────── Reads KB ────────────────────► Reads KB
```

No git credentials. No remote repo. No session amnesia. The wiki is the source of truth.

---

## What This Does

**Cowork Superpowers** is a Cowork skill that transforms Claude from a code generator into a disciplined software engineer. It enforces five phases for every build project:

| Phase | What Happens | Guard Rails |
|-------|-------------|-------------|
| **0 — SETUP** | Brainstorm spec, lock scope, create KB structure | No code written until spec approved |
| **1 — PLAN** | Break each feature into atomic, testable tasks | No BUILD until plan approved |
| **2 — BUILD** | TDD loop: test → RED → implement → GREEN → save | Never save to KB unless GREEN |
| **3 — REVIEW** | Two-pass agent code review (spec + quality) | No SHIP until review approved |
| **4 — SHIP** | Restore from KB, run full suite, deliver | Full suite must pass before delivery |

**Key features:**
- 🧠 **Session memory** — KnowledgeBank stores every green state; sessions resume in seconds
- 🔴→🟢 **Enforced TDD** — tests must exist and fail before implementation is written
- 🔍 **Two-pass code review** — spec compliance pass + code quality pass via Agent subagents
- 📋 **Structured planning** — atomic tasks with exact file paths and function signatures before any coding
- 🛡️ **Scope enforcement** — brainstorm questions block scope creep before it starts
- 🔄 **Resumable** — interrupted sessions pick up exactly where they left off
- 📦 **Works without git** — KB is the persistence layer; git is optional if a repo is available

**Why it works well in Cowork:**
Cowork's Bash sandbox gives Claude a real Linux environment for running tests. Cowork's file tools give Claude direct access to KnowledgeBank for state persistence. And Cowork's Agent tool enables the parallel-style code review that made the original Superpowers plugin so effective. The pieces were always there — this skill assembles them into a repeatable methodology.

---

## How to Install

### Step 1 — Get the skill files

Download or clone this repository. The skill is a folder with the following structure:

```
superpowers/
├── SKILL.md                    ← master skill (the brain)
├── references/
│   ├── tdd.md                  ← TDD protocol (phases 0–2)
│   ├── code-review.md          ← review protocol (phase 3)
│   ├── git-workflow.md         ← KB persistence + ship protocol (phases 0, 4)
│   └── skill-router.md        ← session startup + state detection
└── templates/
    ├── ProjectIndex.md         ← project state template
    ├── Feature.md              ← per-feature template
    ├── SkillIndex.md           ← routing table template
    └── TestLog.md              ← append-only test log template
```

### Step 2 — Place in your Cowork skills folder

Copy the `superpowers/` folder to your Cowork skills directory:

```
Master 1/.claude/skills/superpowers/
```

The path `Master 1/` refers to whatever folder you have mounted in Cowork. The `.claude/skills/` directory is where Cowork looks for installed skills.

### Step 3 — Verify KnowledgeBank exists

This skill writes to `Master 1/KnowledgeBank/AppDev/`. If you don't already have a KnowledgeBank, create the directory — the skill will initialise its structure on first use.

### Step 4 — Start building

Tell Claude what you want to build. The skill triggers automatically on any development request:

> *"Build me a Streamlit dashboard that reads my KnowledgeBank and shows open questions by domain"*

> *"I want to build a CLI tool that checks my ERM register for stale items"*

> *"Help me code a data processing script that converts breach log JSON to a PDF report"*

Claude will activate Superpowers, confirm the trigger, and start Phase 0 — SETUP.

---

## Usage Example

### Starting a new project

```
You: Build me a compliance dashboard that tracks JDPA breach deadlines

Claude: Superpowers active. No existing project found in KnowledgeBank/AppDev/.
        Starting Phase 0 — SETUP.

        Before I write any code, I need to understand what we're building:
        1. What does this do in one sentence?
        2. Who uses it and what problem does it solve?
        3. What are the 3–5 must-have features for v1.0?
        4. Tech stack preference? (I'd recommend Python + Streamlit for this)
        5. What does "done" look like?

You: [answers]

Claude: Here's your Project Brief:

        PROJECT BRIEF — JDPA Breach Dashboard
        ──────────────────────────────────────
        What it does:  Tracks JDPA s.28 breach notification deadlines in real-time
        Who it's for:  FSC Data Protection Officer — eliminates manual deadline tracking
        Tech stack:    Python + Streamlit
        ──────────────────────────────────────
        Feature 1: OIC Notification Tracker — 72-hour countdown per active breach
        Feature 2: Subject Notification Tracker — 30-day window from OIC notification date
        Feature 3: Breach Log Editor — add/close breaches without touching code
        ──────────────────────────────────────
        Done when: DPO opens browser, sees live RAG status for all active breaches,
                   and can add new breach from the UI
        ──────────────────────────────────────
        AWAITING APPROVAL — approve or tell me what to change.
```

### Resuming a project next session

```
You: [opens new Cowork session]
     Let's continue building the compliance dashboard

Claude: Superpowers active. Reading KnowledgeBank/AppDev/ProjectIndex.md...

        Resuming: JDPA Breach Dashboard
        Phase: 2 — BUILD
        Feature: OIC Notification Tracker
        Last completed: Task 3 — get_oic_deadline_status() ✅ GREEN (2026-04-06)
        Next: Task 4 — get_active_breaches() — test not yet written

        Restoring code from KB snapshot... done.
        Ready. Shall I write the test for Task 4?
```

### The TDD loop in action

```
Phase 2 — BUILD | Feature: OIC Notification Tracker | Task 4

[Claude writes test first]
tests/test_breach_tracker.py::test_get_active_breaches — WRITTEN

[Claude runs test]
$ python -m pytest tests/test_breach_tracker.py::test_get_active_breaches -v
FAILED — NameError: name 'get_active_breaches' is not defined
✅ Confirmed RED — test exists and fails correctly

[Claude writes implementation]
features/breach_tracker.py — get_active_breaches() — WRITTEN

[Claude runs test]
$ python -m pytest tests/test_breach_tracker.py::test_get_active_breaches -v
PASSED — 1 passed in 0.12s
✅ GREEN

[Claude saves to KB]
TestLog.md — appended
Feature_oic_notification.md — Task 4 marked ✅ GREEN, code snapshot updated
ProjectIndex.md — status updated
```

---

## Full Skill Definition

### `SKILL.md` — The Master Skill

```markdown
---
name: superpowers
description: >
  Superpowers — Full-stack app development methodology for Cowork. Mirrors the obra/superpowers
  Claude Code plugin: TDD red-green-refactor, subagent code review, structured planning, and
  skill routing — rebuilt for Cowork using KnowledgeBank as the persistence layer (GitHub replacement).
  Invoke for: "build an app", "build me a [X]", "write the code for", "develop a", "I want to build",
  "help me code", "create a program", "write a script", "build a tool", or any software/app/CLI/
  dashboard/automation request. Also trigger for "resume my app", "continue building", "next feature".
  AUTO-TRIGGER for any multi-feature software project — do not wait for explicit naming.
  Enforces: Brainstorm → Plan → TDD BUILD → Review → Ship.
  KnowledgeBank/AppDev/ stores all project state across sessions.
---

# Superpowers — Cowork App Development Skill

**Version:** 1.0 — April 2026
**Inspired by:** obra/superpowers (Claude Code plugin)
**Adapted for:** Cowork, with KnowledgeBank as persistence layer

---

## Core Philosophy

The original Superpowers plugin enforces four disciplines that transform Claude from a code
generator into a disciplined software engineer: plan before coding, test before implementing,
review before shipping, and commit every green state. This skill brings all four disciplines
into Cowork — with KnowledgeBank replacing GitHub as the session-persistent state store.

The key insight: Cowork's Bash sandbox is ephemeral between sessions, but KnowledgeBank is not.
Every green test state, every spec, every review finding is written to KnowledgeBank/AppDev/
immediately. The next session reads from there and resumes exactly where the last one ended.
No git credentials. No remote repository. No session amnesia.

---

## Session Startup Protocol

Every session begins here — no exceptions.

Read references/skill-router.md now, then execute its Session Startup Routine:

1. Check whether KnowledgeBank/AppDev/ProjectIndex.md exists
   - New project: run the SETUP phase below
   - Existing project: read ProjectIndex.md + SkillIndex.md → skip to the correct phase

2. Announce to Jevaughn:
   "Superpowers active. [New project: running SETUP] OR
   [Resuming: [project name], current phase: [phase], current feature: [feature name]]"

---

## Phase 0 — SETUP (New Projects Only)

Purpose: Establish the KnowledgeBank AppDev structure and lock the project spec
before any code is written.

1. Confirm KB path — default: Master 1/KnowledgeBank/AppDev/
2. Run BRAINSTORM (read references/tdd.md → Brainstorm Protocol section)
3. Write spec to KB — create KnowledgeBank/AppDev/ProjectIndex.md from template
4. Create feature pages — one Feature_[name].md per agreed feature
5. Create TestLog — initialise KnowledgeBank/AppDev/TestLog.md
6. Initialize SkillIndex — write KnowledgeBank/AppDev/SkillIndex.md
7. Human checkpoint — present ProjectIndex and await approval before writing any code

---

## Phase 1 — PLAN (Per Feature)

Purpose: Break each approved feature into granular, testable tasks before implementation.

Read references/tdd.md → Writing Plans section.

For each feature:
1. Read its Feature page from KB
2. Break into tasks — each task must be atomic, testable, and scoped to exact file/function
3. Write the task breakdown back into the Feature page under ## Tasks
4. Human checkpoint: "Feature [name] plan ready. Approve to begin BUILD."

---

## Phase 2 — BUILD (TDD Loop Per Task)

Purpose: Implement each task with test-first discipline. Every green state is saved to KB.

Read references/tdd.md → TDD Loop section for the full protocol.

Loop per task:
  WRITE TEST → RUN (confirm RED) → WRITE IMPL → RUN (confirm GREEN) → SAVE TO KB

- Never write implementation before the test exists
- Never save to KB unless the test is GREEN
- If stuck RED after 3 attempts, escalate to Jevaughn — do not loop silently

---

## Phase 3 — REVIEW (Per Feature)

Purpose: Independent code review before any feature is considered done.

Read references/code-review.md for the full review protocol.

1. Spawn Agent subagent for Pass 1 — Spec Compliance
2. Spawn Agent subagent for Pass 2 — Code Quality
3. Consolidate findings → write to Feature_[name].md under ## Review
4. Human checkpoint: "Review complete. [N critical, M major] issues. Approve to ship."

---

## Phase 4 — SHIP

Purpose: Final assembly, cleanup, and project closure.

Read references/git-workflow.md → Ship Protocol section.

1. Restore full codebase from KB code snapshots
2. Run full test suite — all tests must pass
3. Package deliverable and save to outputs/
4. Update ProjectIndex.md to SHIPPED
5. Append to TestLog.md
6. Present to Jevaughn via present_files

---

## Phase Navigation Rules

- Always announce the current phase at the start of each response during a build session
- Never skip from PLAN to SHIP — BUILD and REVIEW are not optional
- If Jevaughn says "just write it": acknowledge, note the deviation, proceed — but log it
- If session ends mid-phase: save current state to KB; mark task INTERRUPTED in ProjectIndex
```

---

## The KnowledgeBank AppDev Structure

When you run your first project with Superpowers, it creates this directory tree inside your KnowledgeBank:

```
KnowledgeBank/
└── AppDev/
    ├── ProjectIndex.md     ← master state: project name, current phase, feature registry, status history
    ├── SkillIndex.md       ← routing table: which phase is active, which sub-reference to load
    ├── TestLog.md          ← append-only: every test run, every GREEN, every SHIP
    ├── Feature_auth.md     ← spec + tasks + code snapshot + review for the auth feature
    ├── Feature_dashboard.md
    └── Feature_export.md
```

**ProjectIndex.md** is the single most important file. Every session, Claude reads it first. It contains:
- What the project is
- Which phase it's currently in
- A table of all features and their completion status
- A timestamped status history (the audit trail)

**Feature pages** are the per-feature source of truth. They contain the spec, the task checklist (with GREEN/RED status per task), the full code snapshot of every implementation file (updated after each green test), and the review findings. If the bash sandbox is lost between sessions, the entire codebase can be restored from these snapshots.

**TestLog.md** is append-only. It records every test result, every review pass/fail, and every session start/end. It's the project's audit trail.

---

## Comparison with Claude Code Superpowers

| Capability | Claude Code Superpowers | Cowork Superpowers |
|---|---|---|
| TDD enforcement | ✅ RED → GREEN loop | ✅ RED → GREEN loop (same) |
| Structured planning | ✅ Plan before code | ✅ Plan before code (same) |
| Code review | ✅ Parallel Haiku agents | ✅ Sequential Agent passes (two-pass) |
| State persistence | ✅ Git commits | ✅ KnowledgeBank AppDev/ |
| Session resume | ✅ Git log + branch | ✅ ProjectIndex.md + code snapshots |
| Requires git | ✅ Yes | ✅ Optional (git used if available) |
| Works in browser/desktop | ❌ CLI only | ✅ Cowork desktop app |
| No-code friendly | ❌ Terminal required | ✅ Pure Cowork UI |

The main trade-off: Claude Code's parallel agent review is faster. Cowork's two-pass sequential review is slightly slower but catches the same class of issues. In practice, the difference is a few seconds per feature.

---

## Results from the Field

This skill was used to build the **KnowledgeBase Command Centre (KBCC) v1.1** — a Python/Streamlit compliance dashboard for JDPA 2020 / OIC obligations at the Financial Services Commission of Jamaica.

- **62/62 tests passing** across 8 features
- **2-pass review** caught 5 critical/major issues before shipping, including:
  - A JDPA s.28(3) regulatory error (wrong date anchor for subject notification deadline)
  - An obfuscated `__import__` call that would have broken linting
  - A KeyError crash on missing data fields
- **6-cycle Autoresearch loop** on the standalone HTML export reached **97/100** quality score
- **Session resume worked perfectly** across multiple interrupted sessions — KnowledgeBank held all state

---

## Credits and Inspiration

- **[obra/superpowers](https://github.com/Dhravya/superpowers-toolkit)** — the original Claude Code plugin this is based on
- **[Andrej Karpathy — LLM Wiki Brain](https://github.com/karpathy)** — the insight that a markdown wiki can function as LLM working memory across sessions
- **[Karpathy Autoresearch methodology](https://x.com/karpathy)** — objective metric → baseline → one lever per cycle → iterate until plateau

---

## License

MIT. Use it, fork it, adapt it for your own Cowork setup.
