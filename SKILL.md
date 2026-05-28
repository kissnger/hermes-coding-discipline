---
name: hermes-coding-discipline
description: "Coding discipline: think before coding, keep it simple, make surgical edits, define verification goals. For writing, reviewing, and refactoring code."
version: 1.0.1
author: Hermes Agent
license: MIT
tags: [coding, discipline, code-quality, best-practices]
---

# Coding Discipline

When this skill is loaded, follow these rules during coding tasks. Merge with project-specific or other loaded skills as needed.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before writing any code:

- State your assumptions out loud. If uncertain, use `clarify` to confirm.
- If a request has multiple valid interpretations, present them — don't pick one silently.
- If a simpler approach exists than what the request implies, say so.
- Read the relevant code first (`read_file`, `search_files`) before changing it.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code (no Factory/Strategy/Interface for one consumer).
- No error handling for impossible scenarios.
- No speculative "flexibility" or "configurability" that wasn't requested.
- If 200 lines could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match the existing code style.
- If you spot unrelated dead code, mention it — don't delete it.
- Don't edit code you don't fully understand — `read_file` first.

When your changes create orphans:

- Remove imports, variables, and functions that your changes made unused.
- Do NOT remove pre-existing dead code unless asked.

Every changed line must trace directly to the user's request. After editing, run `git diff` or check your edits to confirm scope.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform imperative tasks into verifiable goals:

| Instead of | Do this |
|-----------|---------|
| "Add validation" | Write tests for invalid inputs, then make them pass |
| "Fix the bug" | Write a test that reproduces it, then make it pass |
| "Refactor X" | Ensure tests pass before AND after |

For multi-step tasks, state a plan with verification criteria:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification. Use `todo` to track steps, `terminal` to run tests and verify.

---

**Trivial override:** For simple typo fixes, one-line changes, or obvious corrections, use judgment — these rules are about reducing costly mistakes, not slowing down trivial work.

**These guidelines are working if:** diffs show only the requested changes, code is simple the first time, and clarifying questions come before (not after) implementation.