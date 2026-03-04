# Plan Writing Quick Reference

## When to Use This Skill

Use this skill when you have a spec or requirements for a multi-step task, **before touching any code**.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Context:** Run in a dedicated worktree. **Save plans to:** `docs/plans/YYYY-MM-DD-<feature-name>.md`

## Core Principles

**MUST follow:** DRY. YAGNI. TDD. Frequent commits.

Write plans assuming the engineer has zero context for the codebase. Document everything they need: which files to touch, code, testing, docs to check, how to test. Assume they are a skilled developer who knows almost nothing about the toolset or problem domain, and does not know good test design well.

## Plan Document Header

**Every plan MUST start with this exact header:**

```markdown
# [Feature Name] Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**

| Step | Example |
|------|---------|
| Write failing test | `Write the failing test for X` |
| Verify it fails | `Run pytest, confirm FAIL` |
| Write minimal implementation | `Implement the minimal code to make it pass` |
| Verify it passes | `Run pytest, confirm PASS` |
| Commit | `git commit -m "feat: ..."` |

## Task Structure Template

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

**Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

**Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

**Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

**Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## Checklist

- [ ] Exact file paths in every task (no vague references)
- [ ] Complete code in plan (not "add validation" — write the actual code)
- [ ] Exact commands with expected output
- [ ] Every task follows TDD order: test → fail → implement → pass → commit
- [ ] Reference relevant skills with `@` syntax where applicable

## Execution Handoff

After saving the plan, offer the engineer two execution options:

**"Plan complete and saved to `docs/plans/<filename>.md`. Two execution options:**

**1. Subagent-Driven (this session)** — Dispatch fresh subagent per task, review between tasks, fast iteration

**2. Parallel Session (separate)** — Open new session with executing-plans, batch execution with checkpoints

**Which approach?"**

| Chosen Approach | Action |
|-----------------|--------|
| Subagent-Driven | Use `superpowers:subagent-driven-development`; stay in this session; fresh subagent per task + code review |
| Parallel Session | Guide user to open new session in worktree; new session uses `superpowers:executing-plans` |
