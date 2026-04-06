# TDD Reference — Superpowers Cowork

This reference governs three distinct protocols: Brainstorming (Phase 0), Writing Plans (Phase 1),
and the TDD Build Loop (Phase 2). Read the relevant section when the master skill directs you here.

---

## Brainstorm Protocol (Phase 0)

Brainstorming is not optional and is not abbreviated. Its purpose is to prevent building the wrong
thing — the most expensive mistake in software development. No code is written during brainstorm.

### Questions to ask (in order — stop when answers are sufficient)

1. **Core purpose**: *"What does this app do? Describe it in one sentence as if explaining to
   someone who has never seen software before."*

2. **User and problem**: *"Who uses this? What specific frustration does it eliminate for them?"*

3. **Feature scope**: *"List the 3–5 things the app must do for v1.0. Not nice-to-haves — must-haves."*
   - Push back on scope creep: if Jevaughn lists 8+ features, say:
     > *"That's a v2 roadmap. Which 3–5 are essential for v1.0 to be useful?"*

4. **Tech stack**: *"What language and framework? If unsure, I'll recommend based on the requirements."*
   - Default recommendations:
     - Simple automation / data processing → Python (no framework)
     - Web app with UI → Python/Flask + HTML/CSS/JS (single file where possible)
     - Interactive dashboard → Python + Streamlit (fastest path to working UI)
     - CLI tool → Python with argparse or typer
     - Node/API → Express.js

5. **Done criteria**: *"What does v1.0 look like when it's finished? What can a user do that they
   couldn't do before?"*

6. **Test strategy**: *"How should we verify each feature works? Are there known edge cases?"*

### Brainstorm output

After Jevaughn answers, produce a one-page **Project Brief** and read it back before writing
anything to KB:

```
PROJECT BRIEF — [App Name]
─────────────────────────────────────────
What it does:    [one sentence]
Who it's for:    [user type + problem solved]
Tech stack:      [language + framework]
─────────────────────────────────────────
Feature 1: [name] — [one-sentence description]
Feature 2: [name] — [one-sentence description]
Feature 3: [name] — [one-sentence description]
─────────────────────────────────────────
Done when:       [specific, verifiable condition]
─────────────────────────────────────────
AWAITING APPROVAL — APPROVE / MODIFY
```

Do not proceed to SETUP until Jevaughn approves.

---

## Writing Plans Protocol (Phase 1)

After spec approval, break each feature into tasks. A good task has three properties:
- **Atomic**: one function, one route, one component — not "build the whole login system"
- **Testable**: there is exactly one thing to assert that proves the task is done
- **Scoped**: exact file path and function name are known before writing begins

### Task format

For each task in a feature:

```
Task [N]: [verb + noun — e.g. "Implement user login endpoint"]
  File:      src/auth/login.py (CREATE) OR src/routes/api.js (MODIFY)
  Function:  authenticate_user(username, password) → bool
  Test file: tests/test_auth.py
  Test case: assert authenticate_user("valid", "pass") returns True
             assert authenticate_user("invalid", "wrong") returns False
  Estimate:  ~15 min
```

Do not start writing tests until the full feature plan is approved. If a task cannot be described
at this level of specificity, it is not ready — break it down further.

---

## TDD Build Loop (Phase 2)

This is the core enforcement loop. Follow it exactly for every task. Do not skip steps.

### Step 1 — Write the test first

Using the Write tool, create or update the test file with the test case defined in the plan.

Rules for test writing:
- Test must be specific — test the exact function signature from the plan
- Test must be independently runnable (no shared state across tests unless required)
- Test file lives in `tests/` directory relative to project root
- Use pytest for Python; jest or mocha for JavaScript

**Do not write the implementation file yet.** The test must exist and be runnable before any
implementation code is created.

### Step 2 — Run the test and confirm RED

```bash
cd [project_root] && python -m pytest tests/[test_file].py::test_[name] -v 2>&1
# OR
cd [project_root] && npx jest [test_file] --verbose 2>&1
```

Parse the output. You are looking for:
- `FAILED` or `ERROR` for pytest
- `✕` or `FAIL` for jest

**If the test PASSES at this step**: stop. The test is wrong — it is not testing the right thing,
or the function already exists. Fix the test before proceeding.

**If the test runner is not installed**: install it:
```bash
pip install pytest --break-system-packages
# OR
npm install jest --save-dev
```

### Step 3 — Write the minimal implementation

Using the Write tool, create or update the implementation file.

Rules for implementation:
- Write the minimum code needed to make the test pass — nothing more
- Do not add features or error handling not covered by the current test
- Keep functions small and single-purpose

### Step 4 — Run the test and confirm GREEN

Run the same test command as Step 2.

Parse the output. You are looking for:
- `PASSED` or `1 passed` for pytest
- `✓` or `PASS` for jest

**If still RED after implementation**: read the error carefully. Fix the implementation, not the
test (unless the test was genuinely wrong). If still failing after 3 attempts:
> *"Task [N] is stuck on RED after 3 attempts. Here is the error: [paste error]. Should I try a
> different approach, simplify the implementation, or adjust the test?"*

Do not loop silently.

### Step 5 — Save GREEN state to KnowledgeBank

**This step is mandatory after every green test — not optional.**

Read `references/git-workflow.md` → Feature Snapshot Protocol, then:

1. Append to `KnowledgeBank/AppDev/TestLog.md`:
```
## [YYYY-MM-DD HH:MM] GREEN — [Feature name] — Task [N]
Test: [test file]::[test function name]
Result: PASSED
Implementation: [file path] — [function name]
Notes: [any important implementation decisions]
```

2. Update `KnowledgeBank/AppDev/Feature_[name].md`:
   - Mark Task [N] as `✅ GREEN`
   - Paste current implementation code into `## Code Snapshot` section

3. If all tasks in the feature are GREEN: update Feature status to `COMPLETE — awaiting review`

---

## Running All Tests

After completing all tasks in a feature, run the full test suite:

```bash
cd [project_root] && python -m pytest tests/ -v 2>&1
```

All tests must pass before triggering Phase 3 (REVIEW). If a new task breaks an earlier test,
that task's implementation must be fixed before the feature is considered complete.

---

## Test Output Parsing Reference

| Output pattern | Meaning | Action |
|---|---|---|
| `1 passed` / `✓` | GREEN | Proceed to Step 5 |
| `1 failed` / `✕` | RED | Check error; fix implementation |
| `ERROR` / `ImportError` | Setup error | Fix imports / install deps |
| `No tests ran` | Test discovery failed | Check file naming (`test_*.py`) |
| `ModuleNotFoundError` | Missing dependency | `pip install [module] --break-system-packages` |
