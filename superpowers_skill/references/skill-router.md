# Skill Router Reference — Superpowers Cowork

This reference governs how Superpowers detects the current project state, routes to the
correct phase, and loads the right sub-reference for each action. It runs on every session
startup without being explicitly asked.

---

## What Skill Routing Solves

The original Superpowers used shell scripts to search for and load skills at runtime — dynamic
detection based on the project context. Cowork's skill system is declarative, not programmatic.

The Cowork solution: a `SkillIndex.md` file in KnowledgeBank/AppDev/ acts as a static routing
table. On session startup, Claude reads it and knows exactly which phase and sub-reference
applies to the current work. When the project state changes, the SkillIndex is updated.

---

## Session Startup Routine (run every session)

Execute in this exact order:

### Step 1 — Detect project state

```
Read: KnowledgeBank/AppDev/ProjectIndex.md
```

Parse the `Current Status` field. Map to phase:

| ProjectIndex Status | Phase to enter | Sub-reference to read |
|---|---|---|
| `NEW` or file does not exist | Phase 0 — SETUP | references/git-workflow.md (init) + references/tdd.md (brainstorm) |
| `SETUP COMPLETE` | Phase 1 — PLAN | references/tdd.md (Writing Plans) |
| `PLANNING — Feature [X]` | Phase 1 — PLAN | references/tdd.md (Writing Plans) |
| `BUILDING — Feature [X] — Task [N]` | Phase 2 — BUILD | references/tdd.md (TDD Loop) |
| `INTERRUPTED — Phase 2 — Feature [X]` | Phase 2 — BUILD (resume) | references/tdd.md + references/git-workflow.md |
| `COMPLETE — awaiting review` | Phase 3 — REVIEW | references/code-review.md |
| `INTERRUPTED — Phase 3` | Phase 3 — REVIEW (resume) | references/code-review.md |
| `ALL FEATURES APPROVED` | Phase 4 — SHIP | references/git-workflow.md (Ship Protocol) |
| `SHIPPED` | Project complete | No phase — offer new project or maintenance |

### Step 2 — Load current feature context

```
Read: KnowledgeBank/AppDev/Feature_[current feature].md
```

From this page, extract:
- Feature name and description
- Task list and which tasks are `✅ GREEN` vs pending
- Any `## Review` findings that are unresolved
- The `## Code Snapshot` (for session restore if sandbox was cleared)

### Step 3 — Load test history

```
Read: last 10 entries of KnowledgeBank/AppDev/TestLog.md
```

This tells you:
- What was last tested and what the result was
- Whether the session ended cleanly or was interrupted
- How many tasks are complete

### Step 4 — Announce state to Jevaughn

Always announce clearly:

**New project:**
> *"Superpowers active. No existing project found. Starting Phase 0 — SETUP."*

**Resuming:**
> *"Superpowers active. Resuming: [Project Name].*
> *Current phase: [X] | Feature: [Feature Name] | Last completed: [Task N — task name]*
> *[If interrupted]: Session ended mid-task [N]. Restoring from KB snapshot.*
> *Ready to continue. Shall I pick up where we left off?"*

---

## SkillIndex.md Structure

The SkillIndex is a living routing table. Update it whenever the project structure changes
(new feature added, phase changes, etc.).

```markdown
# SkillIndex — [Project Name]

## Active Sub-Skills
| Phase | Sub-reference | Status |
|---|---|---|
| Phase 0 — SETUP | references/git-workflow.md (init) | ✅ Complete |
| Phase 0 — BRAINSTORM | references/tdd.md (Brainstorm Protocol) | ✅ Complete |
| Phase 1 — PLAN | references/tdd.md (Writing Plans) | ✅ Complete |
| Phase 2 — BUILD | references/tdd.md (TDD Loop) | 🔄 Active |
| Phase 3 — REVIEW | references/code-review.md | ⏳ Pending |
| Phase 4 — SHIP | references/git-workflow.md (Ship Protocol) | ⏳ Pending |

## Feature Registry
| Feature File | Status | Tasks Complete |
|---|---|---|
| Feature_[name].md | [PLANNING / BUILDING / COMPLETE / APPROVED / SHIPPED] | [N/total] |

## Routing Notes
[Any project-specific routing decisions — e.g., "Feature_auth must complete before Feature_dashboard"]
```

---

## Updating the SkillIndex

Update the SkillIndex at these events:

| Event | Update |
|---|---|
| Phase 0 SETUP complete | Mark Phase 0 rows ✅; set Phase 1 to 🔄 Active |
| Feature plan approved | Add feature to Feature Registry; set BUILD to 🔄 Active |
| Feature all GREEN | Update Feature Registry status to COMPLETE |
| Review APPROVED | Update Feature Registry status to APPROVED |
| All features APPROVED | Set Phase 4 to 🔄 Active |
| SHIPPED | Set all phases to ✅; add SHIPPED date |

---

## Routing Edge Cases

### Multiple features in parallel
If Jevaughn wants to work on two features concurrently (e.g., Feature A and Feature B both
in Phase 2), handle by:
- Maintaining separate Feature pages for each
- Prefixing TestLog entries clearly with the feature name
- Asking Jevaughn which feature to work on at session start if both are `BUILDING`
- Never interleave code from two features in the same test run

### Feature dependency
If Feature B depends on Feature A (e.g., a dashboard depends on a data layer):
- Note the dependency in both Feature pages under `## Dependencies`
- Do not begin Feature B Phase 2 BUILD until Feature A is `APPROVED`
- Add a `Routing Note` to SkillIndex.md: "Feature_B requires Feature_A APPROVED"

### Abandoned project
If a project has been `INTERRUPTED` for more than 30 days (check `Last session` in ProjectIndex):
- Surface this to Jevaughn: *"This project was last worked on [N] days ago. The code snapshot
  in KnowledgeBank is still intact. Would you like to resume, start fresh, or archive it?"*
- Do not auto-resume abandoned projects — confirm intent first

### New feature added mid-project
If Jevaughn adds a feature after SETUP:
1. Create new `Feature_[name].md` from template
2. Add to Feature Registry in SkillIndex
3. Run Phase 1 PLAN for the new feature before returning to Phase 2 on others
4. Update ProjectIndex to reflect the new feature

---

## ProjectIndex Status Update Protocol

Update `ProjectIndex.md` Current Status field at every phase transition:

```markdown
## [YYYY-MM-DD HH:MM] Status change: [old status] → [new status]
Reason: [one sentence — e.g., "All tasks in Feature_auth GREEN; entering review"]
```

This creates an audit trail of the project timeline within the ProjectIndex itself.
