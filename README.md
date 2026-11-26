# agent-scaffold

Version-controlled base scaffold for pi-based coding agent projects.

## What it gives you

Running `bin/bootstrap` inside a project root copies in:

| Item | Destination | Overwrite? |
|---|---|---|
| 16 agent skills | `.pi/skills/` | Yes — scaffold is base, `git diff` to review |
| AGENTS.md template | `AGENTS.md` | No — skipped if exists (project customisations) |
| Gitignore entries | `.gitignore` | Append-only, skips dupes |
| Empty dirs | `.scratch/`, `docs/agents/` | Idempotent |

## Usage

```bash
cd ~/Documents/projects/my-new-project
~/Documents/projects/agent-scaffold/bin/bootstrap
```

Or add `~/Documents/projects/agent-scaffold/bin` to your `$PATH` and just run `bootstrap`.

## After bootstrap

1. Fill in `## Tech Stack` and `## Architecture` in `AGENTS.md`
2. In Pi, run `/setup-agent-skills` to configure issue tracker + triage labels + domain docs
3. If using kanban-md: `kanban-md init --name "PROJECT_NAME"`

## Updating skills

Edit the skill in this repo, commit, then re-run `bootstrap` in target projects.

Re-running is safe — skills overwrite (that's the point), AGENTS.md is preserved, gitignore is append-only.

Use `git diff` in the target project after re-running to review what changed. `git checkout` individual files to revert project-specific customisations.

## kanban-md skill drift

The `kanban-md` and `kanban-based-development` skills are version-pinned to the CLI. When you upgrade `kanban-md`, update them here:

```bash
kanban-md skill update    # updates in the scaffold's skills/ dir
git commit -am "chore: update kanban-md skills to v$(kanban-md --version)"
```

Then re-run `bootstrap` in target projects.

## Recommended Issue Tracking

[kanban-md](https://github.com/antopolskiy/kanban-md) — Markdown-native kanban board in your repo.

## Companion Pi Extensions

These extensions are **required** by the scaffold:

| Extension | Repo |
|---|---|
| Pi-Astrolabe | https://github.com/tech4ge/Pi-Astrolabe |
| Pi-Simple-Subagents | https://github.com/tech4ge/Pi-Simple-Subagents |

## Strongly Recommended Additions

| Tool | Repo |
|---|---|
| rtk | https://github.com/rtk-ai/rtk |

## Skills included

| Skill | Purpose |
|---|---|
| `caveman` | Ultra-compressed communication mode |
| `diagnose` | Disciplined bug diagnosis loop |
| `frontend-design` | Production-grade UI with high design quality |
| `grill-with-docs` | Stress-test plans against domain model |
| `improve-codebase-architecture` | Find deepening and refactoring opportunities |
| `kanban-based-development` | Autonomous parallel-safe dev workflow |
| `kanban-md` | kanban-md CLI command reference |
| `review` | Pre-merge code review via subagent |
| `setup-agent-skills` | Configure issue tracker, triage labels, domain docs |
| `shadcn` | shadcn/ui component management |
| `supabase-postgres-best-practices` | Postgres performance from Supabase |
| `tdd` | Test-driven development red-green-refactor |
| `to-issues` | Break plans into vertical-slice issues |
| `to-prd` | Turn context into a PRD |
| `triage` | Issue triage state machine |
| `vercel-react-best-practices` | React/Next.js performance from Vercel |
| `zoom-out` | Holistic codebase review |

---

Built and used in production by [Tech4ge](https://tech4ge.au) — managed agentic systems for Australian mid-market businesses. We run our own company on these tools.

