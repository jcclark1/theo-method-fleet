# theo-method-fleet (pruned derivative)

Pruned derivative of [BeLazy167/theo-method-fleet](https://github.com/BeLazy167/theo-method-fleet) at `19117b8`. That repo is an unofficial reconstruction of the agent setup Theo Browne shows in [this video](https://youtu.be/e1snsuY4lTI). Not affiliated with Theo, T3 or the upstream author. The upstream repo has no license file, so this is shared on the same basis as upstream is: public on GitHub, with its full git history kept for attribution. If the upstream author objects, it will be taken down. The `upstream` remote is still configured.

## What is here

| Path | What it is |
|---|---|
| `boxes/machines.json` | Fleet inventory: the boxes, roles, platforms, harnesses. Source of truth for the skills below. |
| `HOW_TO_SET_UP_A_BOX.md` | Runbook for provisioning or repairing a box. |
| `skills/command-center/` | Leader-only skills: `ccusage-fleet`, `provision-box`. |
| `skills/universal/audit-agent-history/` | Skill: audit past session transcripts for recurring failure modes. Adapted from upstream `scratch-log-audit/`. |
| `corefiles/AGENTS.md` | Candidate global rules. Not applied automatically. |
| `examples/project-agents-md/` | Template for a project-level `AGENTS.md`. |
| `AGENTS.md` | Rules for writing skill descriptions and global files. |

Skills and global instructions are distributed by the parent `admin` repo (`scripts/install.sh`), not by this repo. Upstream's render/rsync pipeline was removed because `rsync --delete` into a skills directory conflicts with symlinked skills from several sources.

## What was removed, and why

- `babysit-pr`, `file-pr`: approximations of Theo's real skills, which live in [t3dotgg/tstack](https://github.com/t3dotgg/tstack).
- `file-upload`, `postplan-read`, `html-communication`, `services/`: depend on Theo's file host and the PostPlan service.
- `bin/render`, `bin/install-local`, `snapshots/`: the rsync pipeline, replaced by `admin/scripts/install.sh`.
- `tests/`, `bin/test-descriptions`: prompts specific to the removed skills. Lessons kept in `AGENTS.md`.

Anything removed can be recovered from history before commit `3c75e64`.
