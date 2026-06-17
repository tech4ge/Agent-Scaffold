---
name: to-issues
description: Break a plan, spec, or PRD into independently-grabbable issues on the project issue tracker using tracer-bullet vertical slices. Use when user wants to convert a plan into issues, create implementation tickets, or break down work into issues.
---

# To Issues

Break a plan into independently-grabbable issues using vertical slices (tracer bullets).

The issue tracker and triage label vocabulary should have been provided to you — run `/setup-agent-skills` in Pi if not.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes an issue reference (task ID, issue number, URL, or path) as an argument, fetch it from the issue tracker and read its full body and comments.

For kanban-md: `kanban-md show ID`

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Issue titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

### 3. Draft vertical slices

Break the plan into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

Slices may be 'HITL' or 'AFK'. HITL slices require human interaction, such as an architectural decision or a design review. AFK slices can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

<vertical-slice-rules>
- Each slice delivers a narrow but COMPLETE path through every layer (schema, API, UI, tests)
- A completed slice is demoable or verifiable on its own
- Prefer many thin slices over few thick ones
</vertical-slice-rules>

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each slice, show:

- **Title**: short descriptive name
- **Type**: HITL / AFK
- **Blocked by**: which other slices (if any) must complete first
- **User stories covered**: which user stories this addresses (if the source material has them)

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the dependency relationships correct?
- Should any slices be merged or split further?
- Are the correct slices marked as HITL and AFK?

Iterate until the user approves the breakdown.

### 5. Publish the issues to the issue tracker

For each approved slice, publish a new issue to the issue tracker. These issues are considered ready for AFK agents, so publish them in `todo` status unless instructed otherwise. HITL slices get the `needs-human` tag.

Publish issues in dependency order (blockers first) so you can reference real task IDs in the `--depends-on` field.

#### For kanban-md

```bash
# Create a parent task for the PRD if one doesn't exist
kanban-md create "PRD: FEATURE_NAME" --tags prd --priority high --body "PRD at .scratch/<feature>/PRD.md"

# Create each slice — AFK (default)
kanban-md create "TITLE" --status todo --priority PRIORITY --parent PARENT_ID --body "BODY"

# Create each slice — HITL
kanban-md create "TITLE" --status todo --tags needs-human --priority PRIORITY --parent PARENT_ID --body "BODY"

# Add dependency links
kanban-md edit CHILD_ID --add-dep BLOCKER_ID
```

Use the issue body template below for `--body`.

<issue-template>
## Parent

A reference to the parent task or PRD path (e.g. `.scratch/<feature>/PRD.md`).

## What to build

A concise description of this vertical slice. Describe the end-to-end behavior, not layer-by-layer implementation.

Avoid specific file paths or code snippets — they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it here and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- A reference to the blocking task (if any)

Or "None — can start immediately" if no blockers.

</issue-template>

Do NOT close or modify any parent task.
