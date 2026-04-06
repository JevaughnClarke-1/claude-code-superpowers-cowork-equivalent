# Git/KB Workflow Reference — Superpowers Cowork

This reference governs how KnowledgeBank replaces GitHub as the persistence layer for all
app development projects in Cowork. It also covers optional git integration when a mounted
folder with a git repository is available.

---

## The Core Problem This Solves

Cowork's Bash sandbox is ephemeral. When a session ends, the sandbox state is lost. Without
a persistence strategy, a multi-session build project loses all code between sessions.

The solution: **KnowledgeBank/AppDev/ is the source of truth**. Every green test state, every
spec, every review finding is written to KnowledgeBank immediately after it is produced. The
next session reads from there and resumes exactly where the last one ended.

---

## KnowledgeBank AppDev Structure

```
KnowledgeBank/AppDev/
├── ProjectIndex.md        ← master project state (read on every session start)
├── SkillIndex.md          ← skill routing table
├── TestLog.md             ← append-only log of all test results
└── Feature_[name].md      ← one page per feature (spec + tasks + code + review)
```

**Default path**: `Master 1/KnowledgeBank/AppDev/`

---

## Initialisation Protocol (Phase 0 — SETUP)

Run this exactly once per project:

1. Confirm `KnowledgeBank/AppDev/` path with Jevaughn
2. Create the directory if it doesn't exist
3. Write `ProjectIndex.md` from template `templates/ProjectIndex.md`
4. Write `SkillIndex.md` from template `templates/SkillIndex.md`
5. Write `TestLog.md` from template `templates/TestLog.md`
6. For each agreed feature, write `Feature_[name].md` from template `templates/Feature.md`

Naming convention for feature files: `Feature_` + lowercase, underscore-separated feature name.
Example: `Feature_user_auth.md`, `Feature_dashboard.md`, `Feature_export_csv.md`

---

## Session Startup Routine

**Run at the start of every session — before any other action.**

```
1. Read KnowledgeBank/AppDev/ProjectIndex.md
2. Read KnowledgeBank/AppDev/SkillIndex.md
3. Identify current phase and current feature from ProjectIndex
4. Read KnowledgeBank/AppDev/Feature_[current feature].md
5. Read last 5 entries of KnowledgeBank/AppDev/TestLog.md
6. Announce: "Resuming [project name]. Phase: [X]. Feature: [Y]. Last completed task: [Z]."
```

If `ProjectIndex.md` does not exist → new project → run Phase 0 SETUP.

---

## Feature Snapshot Protocol (after every GREEN test)

This is called from `references/tdd.md` Step 5. Execute in full after every green test.

### 1. Append to TestLog.md

```markdown
## [YYYY-MM-DD HH:MM] GREEN — [Feature] — Task [N]: [task name]
- Test file: tests/[filename].py::[test_function]
- Result: PASSED
- Implementation: [file path] — [function/class name]
- Notes: [any implementation decisions or edge cases handled]
```

### 2. Update Feature_[name].md

In the `## Tasks` section, mark the task:
```
- [x] Task N: [name] — ✅ GREEN [YYYY-MM-DD]
```

In the `## Code Snapshot` section, paste the **full current state** of the implementation file(s)
modified by this task. Always replace — do not append code snippets. The snapshot is the full file.

```markdown
## Code Snapshot — last updated [YYYY-MM-DD HH:MM]

### [filename.py]
```python
[full file contents]
```

### [another_file.py]
```python
[full file contents]
```
```

### 3. Update ProjectIndex.md

Update the feature status row:
```
| Feature_[name] | IN PROGRESS | [N/total] tasks GREEN | [YYYY-MM-DD] |
```

---

## Session-End Protocol

Before ending any session mid-project:

1. Save the current state of all open files to their Feature pages (even if not GREEN)
2. Mark any in-progress task as `⏸ INTERRUPTED` in the Feature page
3. Update `ProjectIndex.md`:
   ```
   Status: INTERRUPTED — Phase [X] — Feature [name] — Task [N]
   Last session: [YYYY-MM-DD]
   Resume from: [exact next action]
   ```
4. Append to `TestLog.md`:
   ```
   ## [YYYY-MM-DD HH:MM] SESSION END — [project name]
   - Phase: [X]
   - Feature: [name]
   - Last completed task: [N]
   - Interrupted mid-task: [Yes/No — task name if yes]
   ```

---

## Ship Protocol (Phase 4)

When all features are COMPLETE and APPROVED:

1. **Restore final codebase from KB**: Read all `## Code Snapshot` sections across all Feature
   pages and reconstruct the full project file tree using the Write tool

2. **Run full test suite** to confirm all tests pass on the restored codebase:
   ```bash
   cd [project_root] && python -m pytest tests/ -v 2>&1
   ```

3. **Package the deliverable**:
   - For a Python app: create a zip containing all source files + `requirements.txt`
   - For a web app: single `index.html` or zip of `src/` directory
   - For a CLI tool: single Python file with shebang line
   - Save to `/sessions/intelligent-pensive-feynman/mnt/outputs/[project_name]_v1.0/`

4. **Final KB update**:
   - Update `ProjectIndex.md` status to `SHIPPED — [YYYY-MM-DD]`
   - Append to `TestLog.md`:
     ```
     ## [YYYY-MM-DD] SHIPPED — [project name] v1.0
     - Features shipped: [list]
     - Total tasks: [N]
     - Total test runs: [count from log]
     ```

5. **Present to Jevaughn** via `present_files` tool

---

## Optional Git Integration

If Jevaughn has mounted a folder containing an initialised git repository, git can be used
**alongside** KnowledgeBank (not instead of it). KB remains the primary persistence layer;
git provides additional version history.

When git is available:

After each Feature Snapshot (GREEN state):
```bash
cd [mounted_project_path]
git add -A
git commit -m "feat([feature-name]): Task [N] GREEN — [task name]"
```

At Phase 4 SHIP:
```bash
git tag v1.0 -m "v1.0 shipped [YYYY-MM-DD]"
git push origin main  # only if Jevaughn explicitly asks to push
```

**Never auto-push** without explicit instruction. Never force-push. Never commit sensitive data
(API keys, passwords) — if spotted in code snapshots, flag immediately and redact.

### Checking if git is available
```bash
git -C [mounted_path] status 2>&1
```
If output contains `not a git repository` or an error, skip git and use KB only.

---

## Restoring Code from KB

If the Bash sandbox has been cleared and code needs to be restored:

1. Read all Feature pages from KB in feature-completion order
2. For each Feature page, read `## Code Snapshot`
3. Use Write tool to recreate each file at its original path
4. Run full test suite to verify restoration

This is the recovery path if a session ends unexpectedly. The KB snapshot is always the
authoritative version — never the sandbox, which is ephemeral.
