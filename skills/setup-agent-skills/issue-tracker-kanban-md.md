# Issue tracker: kanban-md

Issues live as tasks on a kanban board managed by the `kanban-md` CLI.

## Board setup

If `kanban/config.yml` does not exist in the repo root, run:

```bash
kanban-md init --name "PROJECT_NAME"
```

Replace `PROJECT_NAME` with the board name (usually the repo/project name).

If the board already exists, do not reinitialize — the existing board is the source of truth.

## Conventions

- PRDs live in `.scratch/<feature-slug>/PRD.md` — reference the path from the parent task body
- Review notes live in `.scratch/<feature-slug>/review.md` — reference the path from the task body
- All implementation issues are kanban tasks created via `kanban-md create`
- Use `--compact` for listing commands to keep output token-efficient
- Use `kanban-md show ID` (default format) to read task details

## Status → triage role mapping

Triage roles are expressed as **tags** on tasks, not as separate statuses. The board columns stay pure flow:

| Triage role | kanban status | Tag |
|---|---|---|
| `needs-triage` | `backlog` | `needs-triage` |
| `needs-info` | `backlog` | `needs-info` |
| `ready-for-agent` | `todo` | _(no tag needed — default for `todo`)_ |
| `ready-for-human` | `todo` | `needs-human` |
| `wontfix` | `archived` | _(no tag needed)_ |

## When a skill says "publish to the issue tracker"

```bash
kanban-md create "TITLE" --status todo --priority PRIORITY --tags TAGS --body "BODY"
```

For a task with a PRD parent, use `--parent PARENT_ID`:

```bash
kanban-md create "TITLE" --parent PARENT_ID --status todo --priority PRIORITY --body "BODY"
```

## When a skill says "fetch the relevant ticket"

```bash
kanban-md show ID
```

The user will normally pass the task ID or a reference to it.

## When a skill says "apply a triage label"

Use tags and status moves, not a `Status:` line:

| Desired state | Command |
|---|---|
| `needs-triage` | `kanban-md move ID backlog && kanban-md edit ID --add-tag needs-triage` |
| `needs-info` | `kanban-md move ID backlog && kanban-md edit ID --add-tag needs-info --block "Waiting on reporter for info"` |
| `ready-for-agent` | `kanban-md move ID todo && kanban-md edit ID --remove-tag needs-triage --remove-tag needs-info --remove-tag needs-human` |
| `ready-for-human` | `kanban-md move ID todo && kanban-md edit ID --add-tag needs-human --remove-tag needs-triage --remove-tag needs-info` |
| `wontfix` | `kanban-md archive ID` |

## Task body template

```markdown
## Parent

Path to PRD (e.g. `.scratch/<feature>/PRD.md`) or parent task ID.

## What to build

Concise end-to-end description of this vertical slice.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- Reference to blocking ticket, or "None — can start immediately"
```
