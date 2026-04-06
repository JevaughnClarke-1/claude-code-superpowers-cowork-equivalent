# Code Review Reference — Superpowers Cowork

This reference governs Phase 3 (REVIEW). It describes how to conduct two-pass code review
using Cowork's Agent tool, consolidate findings, and write them to KnowledgeBank.

---

## Why Two Passes

The original Superpowers dispatched parallel Haiku-powered agents for review. In Cowork,
agents run sequentially, so we compensate with two focused passes on different dimensions:

- **Pass 1 — Spec Compliance**: Did the code do what the spec said it should do?
- **Pass 2 — Code Quality**: Is the code readable, robust, and maintainable?

Two focused passes consistently catch more issues than one combined pass.

---

## Pre-Review Checklist

Before spawning any review agent, confirm:
- [ ] All tasks in the feature are marked `✅ GREEN` in the Feature page
- [ ] Full test suite passes (no regressions from this feature)
- [ ] Feature page in KB contains current code snapshot

If any item is unchecked, do not proceed to review. Fix the failing condition first.

---

## Pass 1 — Spec Compliance Review

### What to spawn

Spawn an Agent with this exact briefing:

```
You are a senior code reviewer performing a spec compliance check.

SPEC (what the feature was supposed to do):
[Paste the feature's ## Tasks section from KnowledgeBank/AppDev/Feature_[name].md]

CODE TO REVIEW:
[Paste the ## Code Snapshot section from the same Feature page]

TEST RESULTS:
[Paste the relevant entries from KnowledgeBank/AppDev/TestLog.md for this feature]

Your job:
1. For each task in the spec, verify the implementation matches the defined function
   signature, input/output behaviour, and acceptance criteria.
2. Identify any task whose implementation deviates from its spec — even if the test passes
   (tests can be wrong; spec is the authority).
3. Identify any spec requirement that has no corresponding test.
4. Do NOT evaluate code style, readability, or performance — that is Pass 2.

Output format:
## Spec Compliance Review — [Feature name]
### CRITICAL (spec violated — must fix before shipping)
- [Task N]: [specific deviation]
### MAJOR (partial compliance — test may not cover the gap)
- [Task N]: [what's missing]
### MINOR (acceptable deviation — note for future)
- [Task N]: [observation]
### Untested requirements
- [requirement with no test]
### VERDICT: [PASS / FAIL — reason in one sentence]
```

### Reading the output

- **CRITICAL items**: fix before Phase 4 — these are functional failures
- **MAJOR items**: fix if time permits; log as open question in Feature page if deferred
- **Untested requirements**: add tests; do not ship untested code without Jevaughn's approval

---

## Pass 2 — Code Quality Review

### What to spawn

After Pass 1 is complete (and any CRITICALs fixed), spawn a second Agent:

```
You are a senior code reviewer performing a code quality review.

CODE TO REVIEW:
[Paste the ## Code Snapshot section from KnowledgeBank/AppDev/Feature_[name].md]

LANGUAGE / FRAMEWORK: [e.g., Python/Flask, Node/Express]

Your job:
1. Readability: Are functions named clearly? Is logic easy to follow without comments?
2. Edge cases: Are inputs validated? What happens with empty input, None, or unexpected types?
3. Error handling: Are exceptions caught? Are error messages informative?
4. Duplication: Is logic repeated that should be a shared function?
5. Security basics: Any hardcoded secrets, SQL injection risks, or unvalidated user input?

Do NOT re-check spec compliance — that was Pass 1.

Output format:
## Code Quality Review — [Feature name]
### CRITICAL (security risk or crash-prone — must fix)
- [file:line]: [issue + recommended fix]
### MAJOR (will cause bugs or maintenance pain)
- [file:line]: [issue + recommended fix]
### MINOR (style, naming, readability)
- [file:line]: [suggestion]
### VERDICT: [PASS / FAIL — reason in one sentence]
```

---

## Consolidation

After both passes, consolidate findings into a single review summary:

```markdown
## Review — [Feature name] — [YYYY-MM-DD]

### Pass 1 (Spec Compliance): [PASS / FAIL]
[Paste critical/major findings only — skip minor unless blocking]

### Pass 2 (Code Quality): [PASS / FAIL]
[Paste critical/major findings only]

### Action Required
- [ ] [specific fix — assignee: Claude]
- [ ] [decision needed — assignee: Jevaughn]

### Overall: [APPROVED / NEEDS WORK]
```

Write this to `KnowledgeBank/AppDev/Feature_[name].md` under `## Review`.

---

## Human Checkpoint

Present the consolidated review to Jevaughn:

> *"Review complete for [feature name]. [N critical, M major, P minor issues across both passes].
> Overall verdict: [APPROVED / NEEDS WORK].
> [If NEEDS WORK]: Here are the [N] items requiring action before shipping: [list].
> Approve to proceed to Phase 4, or tell me which items to fix first."*

Do not proceed to Phase 4 without explicit approval.

---

## Review Failure Recovery

If a feature fails review (critical items found):
1. Fix the critical items (loop back to Phase 2 TDD for each fix — new test for the fix if applicable)
2. Re-run only the affected tests to confirm GREEN
3. Re-run Pass 1 only (Pass 2 is usually stable after targeted fixes)
4. Re-present to Jevaughn

Do not re-review from scratch unless the fix was substantial. Targeted re-review is faster and
less likely to introduce new issues.

---

## What Review Does NOT Do

- Review does not replace testing — tests must pass before review
- Review does not guarantee production-ready code — it raises the bar, not achieves perfection
- Review does not make architectural decisions — those belong to Phase 0 Brainstorm
- A PASS verdict does not mean "perfect" — it means "acceptable for v1.0 shipping"
