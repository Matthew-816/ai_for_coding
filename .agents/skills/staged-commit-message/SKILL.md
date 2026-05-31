---
name: staged-commit-message
description: Generate a concise commit summary and commit description from the user's currently staged Git changes only, without modifying the index or creating a commit.
---

# Staged Commit Message Skill

## Overview

Generate a commit summary and commit description for changes that are already staged in Git.

## Rules

- Inspect staged changes only.
- Do not include unstaged or untracked changes in the commit message.
- Do not stage files, unstage files, amend commits, or create a commit unless the user explicitly asks.
- If there are no staged changes, say that clearly and stop.
- Prefer the repository's existing commit style when it is obvious from recent commits.
- Keep the summary imperative, specific, and no longer than 72 characters.
- Keep the description as point form bullets focused on what changed and why it matters.
- Mention tests only when the staged diff or the current task gives concrete evidence.

## Workflow

### 1. Check Staged Changes

Run:

```bash
git diff --cached --stat
git diff --cached --name-status
```

If both commands show no staged files, respond:

```text
There are no staged changes to summarize.
```

### 2. Read The Staged Diff

Run:

```bash
git diff --cached
```

For large diffs, inspect focused patches:

```bash
git diff --cached -- path/to/file
```

### 3. Infer Local Commit Style

Optionally inspect recent commit subjects:

```bash
git log -n 20 --pretty=format:%s
```

Use Conventional Commit prefixes only if the repository clearly uses them or the user asks for them.

### 4. Generate Output

Return exactly this shape unless the user asks for a different format:

```text
Commit summary:
<single-line imperative summary>

Commit description:
- <bullet describing a meaningful staged change>
- <bullet describing another meaningful staged change, if needed>
```

## Quality Checklist

- The summary names the primary behavior or code path changed.
- The description uses point form and covers meaningful staged changes without listing every trivial edit.
- The message does not mention files that are only unstaged or untracked.
- The message does not invent tests, issue numbers, or motivation that is not visible from context.
- The final text is ready to paste into `git commit`.
