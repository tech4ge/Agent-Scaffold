# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label/tag strings used in this repo's issue tracker.

## For GitHub / GitLab / Local Markdown trackers

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the right-hand column to match whatever vocabulary you actually use.

## For kanban-md tracker

Triage roles are expressed as **tags** on tasks. The board statuses stay pure flow columns (`backlog → todo → in-progress → review → done → archived`).

| Label in mattpocock/skills | kanban status | Tag to apply/remove | Meaning                                  |
| -------------------------- | ------------- | ------------------- | ---------------------------------------- |
| `needs-triage`             | `backlog`     | `needs-triage`      | Maintainer needs to evaluate this issue  |
| `needs-info`               | `backlog`     | `needs-info`        | Waiting on reporter for more information |
| `ready-for-agent`          | `todo`        | _(none)_            | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `todo`        | `needs-human`       | Requires human implementation            |
| `wontfix`                  | `archived`    | _(none)_            | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"):

| Desired state | Command |
|---|---|
| `needs-triage` | `kanban-md move ID backlog && kanban-md edit ID --add-tag needs-triage` |
| `needs-info` | `kanban-md move ID backlog && kanban-md edit ID --add-tag needs-info --block "Waiting on reporter for info"` |
| `ready-for-agent` | `kanban-md move ID todo && kanban-md edit ID --remove-tag needs-triage --remove-tag needs-info --remove-tag needs-human` |
| `ready-for-human` | `kanban-md move ID todo && kanban-md edit ID --add-tag needs-human --remove-tag needs-triage --remove-tag needs-info` |
| `wontfix` | `kanban-md archive ID` |

Filter by triage state using tags:

```bash
kanban-md list --compact --tag needs-triage          # needs evaluation
kanban-md list --compact --tag needs-info             # waiting on reporter
kanban-md list --compact --tag needs-human            # needs human hands
kanban-md list --compact --status todo --not-blocked  # pickable by agents
```
