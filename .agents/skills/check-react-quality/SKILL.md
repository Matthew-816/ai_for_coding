---
name: check-react-quality
description: Improve React code quality in staged or pre-commit changes with minimal, approval-based edits. Use when the user asks to check React quality, fix React ESLint errors, clean React code and styling, enforce small components, remove unused styling/functions, preserve staged behavior before commit, or review React components component-by-component before committing.
---

# Check React Quality

## Purpose

Improve React code quality with the minimum necessary change while preserving the behavior of the user's staged code before commit.

Prioritize:
- small focused components, preferably under 350 lines
- clear props and predictable data flow
- minimal state and derived values instead of duplicated state
- composition over broad configuration
- `useEffect` only for real side effects
- styles kept in the project's primary styling solution, such as SCSS, CSS Modules, Tailwind, or styled components
- removal of unused styling, functions, variables, and imports introduced or made unused by the work
- all relevant ESLint errors fixed

## Mandatory Approval Workflow

Do not begin implementation immediately. First show a concise workflow and ask for approval unless the user has already approved this skill's run in the current turn.

Work component by component:
1. Inspect the staged diff and project scripts.
2. Identify React component groups affected by the staged code.
3. Analyze one component group at a time.
4. Propose all changes for that component group before editing.
5. Wait for explicit approval.
6. Apply only approved changes.
7. Verify the component group.
8. Summarize the completed component group and ask before moving to the next one.

Never batch unrelated components into one edit request unless the user explicitly asks.

## Baseline Inspection

Before proposing changes, gather enough context to protect staged behavior:
- `git diff --staged`
- `git diff`
- package manager and scripts from `package.json`
- ESLint, TypeScript, test, formatter, and styling conventions if present
- affected `.tsx`, `.jsx`, `.ts`, `.js`, and related style files

Use read-only commands first. Do not run dependency installs, broad formatters, or write commands without user approval.

State assumptions explicitly:
- which staged files are in scope
- which package scripts appear relevant
- what the project's primary styling solution appears to be
- what cannot yet be verified

## Component Quality Rules

For each component group, check and edit only the approved minimum:
- Scope: every changed line must trace to an approved purpose; do not refactor unrelated code, rename APIs, add new state libraries, convert styling systems, run broad auto-formatting, or remove pre-existing dead code outside the approved component work.
- Size: flag components above 350 lines and propose the smallest extraction only when it improves focus without changing behavior.
- Props: prefer clear, explicit props; avoid ambiguous bags unless the component genuinely owns the whole object.
- State: remove unnecessary state when a value can be derived from props or existing state.
- Data flow: keep data ownership obvious; avoid hidden mutation and surprising child-to-parent coupling.
- Composition: prefer children or focused subcomponents over large option-heavy components.
- Effects: remove or simplify `useEffect` when it only derives render data; keep effects for external synchronization, subscriptions, timers, browser APIs, or imperative integrations.
- Styling: use the project's primary styling solution, such as SCSS, CSS Modules, Tailwind, or styled components; avoid inline styles unless they match local convention or are necessary for dynamic values.
- Cleanup: remove unused selectors/classes, functions, variables, imports, and exports that are unused because of the approved change.
- ESLint: fix actual ESLint errors; avoid broad rewrites for warnings unless the user asks.

## Proposal Format Before Editing

Before editing a component group, show:

```text
Component group: [files]

Proposed changes:
1. [Change]
   Purpose: [why this improves quality or fixes lint]
   Behavior impact: [none / expected visible change / risk]
   Verification: [focused check]

Approve these changes for this component group?
```

If a possible improvement is larger than necessary, say so and recommend the smaller option.

## Verification

After each approved component group:
- run the most focused available check, such as ESLint for touched files, TypeScript, or a relevant test
- if only broad scripts exist, ask before running them when they may be slow or noisy
- inspect `git diff` for unintended changes
- confirm staged behavior appears preserved
- if verification fails, do not attempt a sweeping fix; revert the unapproved or failing change, report the specific error to the user, and ask for guidance

If verification cannot be run, report:
- what could not be checked
- why
- the smallest next step to confirm it

## Handoff Between Components

After finishing one component group, report:

```text
Completed component group: [files]

Changes made:
1. [Change]
   Purpose: [...]

Verification:
- [check and result]

Caveats:
- [none / specific caveat]

Continue to the next component group?
```

Wait for user approval before analyzing or editing the next component group.

## Final Report

Keep the final response concise:
- components reviewed
- changes made and their purposes
- checks run and results
- ESLint/test issues remaining, if any
- files intentionally left untouched

Do not claim behavior is preserved unless verification supports it. Say "appears preserved" when relying on static checks rather than runtime testing.
