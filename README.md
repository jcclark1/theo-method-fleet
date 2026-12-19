# theo-method-fleet (private fork)

Pruned private fork of [BeLazy167/theo-method-fleet](https://github.com/BeLazy167/theo-method-fleet) at `19117b8`. That repo is an unofficial reconstruction of the agent setup Theo Browne shows in [this video](https://youtu.be/e1snsuY4lTI). Not affiliated with Theo, T3 or the upstream author. The upstream repo has no license file; this fork is private and its full git history is kept for attribution. The `upstream` remote is still configured.

## What is here

| Path | What it is |
|---|---|
| `skills/audit-agent-history/` | Skill: audit past session transcripts for recurring failure modes, then fix the instruction that would have prevented them. Adapted from upstream `scratch-log-audit/`. |
| `corefiles/AGENTS.md` | Candidate global rules. Not applied automatically. |
| `examples/project-agents-md/` | Template for a project-level `AGENTS.md`. |
| `AGENTS.md` | Rules for writing skill descriptions and global files, including lessons from upstream's description-trigger tests. |

## What was removed, and why

- `babysit-pr`, `file-pr`: approximations of Theo's real skills, which live in [t3dotgg/tstack](https://github.com/t3dotgg/tstack).
- `file-upload`, `postplan-read`, `html-communication`: depend on Theo's file host and the PostPlan service.
- `ccusage-fleet`, `provision-box`, `boxes/`, `HOW_TO_SET_UP_A_BOX.md`, `bin/`, `snapshots/`, `services/`: a multi-machine rsync pipeline built around an example fleet. Superseded by the install script in the parent repo.
- `tests/`, `bin/test-descriptions`: prompts specific to the removed skills. Lessons kept in `AGENTS.md`.

Anything removed can be recovered from history before the pruning commit.
