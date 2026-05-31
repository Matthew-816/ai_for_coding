---
name: prepare-staged-react-commit
description: Prepare staged React changes before commit by running an approval-based React quality review and then generating a staged-only commit message. Use when the user asks to review, clean up, or prepare staged React code before committing or pushing.
---

# Prepare Staged React Commit Skill

## Overview

Prepare staged React code for commit with minimum changes:
1. Run `check-react-quality`.
2. Generate a commit message with `staged-commit-message`.

Do not push, commit, stage, or unstage files unless the user explicitly asks.

## Workflow

### 1. Confirm Staged React Changes

Run:

```bash
git diff --cached --stat
git diff --cached --name-status
```

If there are no staged changes, say that clearly and stop.

If the staged changes do not include React-related files, tell the user and ask whether to continue with commit-message generation only.

### 2. Run React Quality Review

Use `check-react-quality`.

Follow its approval workflow exactly:
- inspect staged code and project conventions
- analyze one component group at a time
- show the purpose and behavior impact of each proposed change
- ask before editing each component group
- verify approved edits
- report failures instead of attempting sweeping fixes
- ask before moving to the next component group

### 3. Check Approved Edits

After the quality review, inspect:

```bash
git diff --stat
git diff --name-status
```

If approved quality edits are unstaged, report them clearly and ask whether the user wants to stage them. Do not stage them automatically.

### 4. Generate Commit Message

After the user confirms the desired changes are staged, use `staged-commit-message`.

Generate the commit summary and description from staged changes only.

## Rules

- Preserve staged behavior with the minimum necessary code change.
- Keep quality review edits separate from unrelated work.
- Never include unstaged or untracked files in the commit message.
- Never push, commit, stage, or unstage without explicit user approval.
- Stop and ask for guidance when verification fails.
