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

**Skill ID:** superpowers
**Version:** 1.0 — April 2026
**Inspired by:** obra/superpowers (Claude Code plugin, 2025–2026)
**Adapted for:** Cowork, with KnowledgeBank as persistence layer
**Sub-references:** `references/tdd.md` | `references/code-review.md` | `references/git-workflow.md` | `references/skill-router.md`

---

## Core Philosophy

The original Superpowers plugin enforces four disciplines that transform Claude from a code
generator into a disciplined software engineer: plan before coding, test before implementing,
review before shipping, and commit every green state. This skill brings all four disciplines
into Cowork — with KnowledgeBank replacing GitHub as the session-persistent state store.

The key insight: Cowork's Bash sandbox is ephemeral between sessions, but KnowledgeBank is not.
Every green test state, every spec, every review finding is written to `KnowledgeBank/AppDev/`
immediately. The next session reads from there and resumes exactly where the last one ended.
No git credentials. No remote repository. No session amnesia.

---

## Session Startup Protocol

**Every session begins here — no exceptions.**

Read `references/skill-router.md` now, then execute its Session Startup Routine:

1. Check whether `KnowledgeBank/AppDev/ProjectIndex.md` exists
   - **New project**: run the SETUP phase below
   - **Existing project**: read `ProjectIndex.md` + `SkillIndex.md` → skip to the correct phase

2. Announce to Jevaughn:
   > *"Superpowers active. [New project: running SETUP] OR [Resuming: [project name], current phase: [phase], current feature: [feature name]]"*

---

## Phase 0 — SETUP (New Projects Only)

**Purpose:** Establish the KnowledgeBank AppDev structure and lock the project spec before any code is written.

### Steps

1. **Confirm KB path** — default: `Master 1/KnowledgeBank/AppDev/`. Ask if different.

2. **Run BRAINSTORM** (read `references/tdd.md` → Brainstorm Protocol section):
   Ask Jevaughn these questions before writing a single line of code:
   - What does this app do? (one sentence)
   - Who uses it? What problem does it solve for them?
   - What are the 3–5 core features (no more — scope creep starts here)?
   - What tech stack? (Python/Flask, Node/Express, vanilla HTML/JS, React, CLI, etc.)
   - What does "done" look like for v1.0?

3. **Write spec to KB** — create `KnowledgeBank/AppDev/ProjectIndex.md` from template at `templates/ProjectIndex.md`

4. **Create feature pages** — one `KnowledgeBank/AppDev/Feature_[name].md` per agreed feature, from `templates/Feature.md`

5. **Create TestLog** — initialise `KnowledgeBank/AppDev/TestLog.md` from `templates/TestLog.md`

6. **Initialize SkillIndex** — write `KnowledgeBank/AppDev/SkillIndex.md` from `templates/SkillIndex.md`

7. **Human checkpoint** — present the ProjectIndex to Jevaughn:
   > *"Here is your project spec. Approve to begin Phase 1, or tell me what to change."*
   Do not write any code until approved.

---

## Phase 1 — PLAN (Per Feature)

**Purpose:** Break each approved feature into granular, testable tasks before implementation.

Read `references/tdd.md` → Writing Plans section.

For each feature:
1. Read its Feature page from KB
2. Break into tasks — each task must be:
   - Completable in a single session (≤ 60 min estimated)
   - Testable with a specific, verifiable test case
   - Scoped to exact file paths and function names
3. Write the task breakdown back into the Feature page under `## Tasks`
4. Human checkpoint: *"Feature [name] plan ready. Approve to begin BUILD."*

---

## Phase 2 — BUILD (TDD Loop Per Task)

**Purpose:** Implement each task with test-first discipline. Every green state is saved to KB.

Read `references/tdd.md` → TDD Loop section for the full protocol.

**Summary of the loop per task:**
```
WRITE TEST → RUN (confirm RED) → WRITE IMPL → RUN (confirm GREEN) → SAVE TO KB
```

- Never write implementation before the test exists
- Never save to KB unless the test is GREEN
- If a test cannot be made to pass after 3 attempts, escalate to Jevaughn — do not loop silently

After all tasks in a feature are GREEN:
- Update `Feature_[name].md` status to `COMPLETE — awaiting review`
- Trigger Phase 3 for this feature

---

## Phase 3 — REVIEW (Per Feature)

**Purpose:** Independent code review before any feature is considered done.

Read `references/code-review.md` for the full review protocol.

**Summary:**
1. Spawn Agent subagent with spec + code → produces severity-rated issue list
2. Second Agent pass for code quality (readability, edge cases, error handling)
3. Consolidate findings → write to `Feature_[name].md` under `## Review`
4. Human checkpoint: *"Review complete for [feature]. [N critical, M major, P minor issues]. Approve to ship, or tell me what to fix."*

---

## Phase 4 — SHIP

**Purpose:** Final assembly, cleanup, and project closure.

Read `references/git-workflow.md` → Ship Protocol section.

1. Assemble final deliverable (zip, single file, or directory as appropriate)
2. Save full project snapshot to KB
3. Update `ProjectIndex.md` status to `SHIPPED — [date]`
4. Write session log entry to `KnowledgeBank/AppDev/TestLog.md`
5. Present deliverable to Jevaughn via `present_files`

---

## Phase Navigation Rules

- Always announce the current phase at the start of each response during a build session
- Never skip from PLAN to SHIP — BUILD and REVIEW are not optional
- If Jevaughn says "just write it" or "skip the tests": acknowledge, note the deviation in the
  Feature page, and proceed — but do not silently skip; the deviation is logged
- If session ends mid-phase: save current state to KB before signing off, update ProjectIndex
  with `INTERRUPTED — [phase] — [last completed task]`

---

## Sub-Reference Index

| Reference | When to read | What it governs |
|---|---|---|
| `references/tdd.md` | Phase 0 (Brainstorm), Phase 1 (Planning), Phase 2 (BUILD) | Test writing, test running, RED/GREEN enforcement, KB logging |
| `references/code-review.md` | Phase 3 (REVIEW) | Agent spawning, severity rating, review writing |
| `references/git-workflow.md` | Phase 0 (SETUP), Phase 4 (SHIP), session startup | KB structure, snapshots, session resume |
| `references/skill-router.md` | Every session startup | State detection, phase routing, KB reads |

---

## Error Recovery

| Situation | Action |
|---|---|
| KB path not found | Ask Jevaughn to confirm path; offer to re-initialise |
| Test runner not installed | `pip install pytest --break-system-packages` or `npm install` as appropriate |
| Test stuck RED after 3 attempts | Surface to Jevaughn with exact error — do not silently retry |
| Session interrupted mid-BUILD | Save partial state to KB; mark task `IN PROGRESS` in Feature page |
| Bash sandbox cleared | Read KB — all code snapshots are there; restore from Feature pages |
