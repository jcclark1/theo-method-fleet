# AGENTS.md

Reference patterns for writing agent instructions and skills. Markdown only, no build step.

- `corefiles/AGENTS.md` — candidate global rules (not applied automatically).
- `examples/project-agents-md/` — template for a project-level `AGENTS.md`.
- `skills/universal/audit-agent-history/` — installable skill that audits past transcripts for recurring failures.
- `boxes/machines.json`, `HOW_TO_SET_UP_A_BOX.md`, `skills/command-center/` — the fleet inventory, runbook and leader-only skills. Keep the inventory true; `ccusage-fleet` and `provision-box` read it.

## Rules for editing skills

1. **The description is a trigger, not a summary.** It loads into context on every conversation whether or not the skill fires. Write the conditions under which the model should pull the skill in. If the description holds the whole skill, the model uses it and never reads the body.
   - Bad: `Monitors a PR through review and CI, rebases, and replies to bots.`
   - Good: `Use when the user asks to babysit, monitor, or watch a PR.`
2. **One skill, one trigger.** If a skill answers two different requests, split it.
3. **Bad example, good example.** Models steer better on a contrasting pair than on a paragraph of rules. Pull the bad example from something that actually went wrong.
4. **Shorter is better, as long as the context survives.** Delete lines that restate the obvious. Keep the line that names a specific past failure.
5. **Do not add a skill for a thing that happened once.** Add it when the same correction has been made three times. Use `audit-agent-history` to check.
6. **Negative clauses over-suppress.** Every "Not for X" added to fix one trap can silently break a case the skill should handle. Write exclusions against the skill's purpose, not the trap you just saw.
7. **Test the act, not the noun.** "Not for build artifacts" is wrong, because a crash log is a build artifact worth uploading. "Not when the upload is itself the release step" names what the user is doing.
8. **Triggers are not use cases.** Keep concrete invocation language in the description and supporting cases in the body.

## Rules for editing global files

The global file is not a README. It tells an agent how to work with the user and how to change code. Keep project description out of it. Preferences are defaults: a prompt or a project `AGENTS.md` overrides them, and the agent should say so when they conflict.

When you change a skill's description, show the old and new text side by side. Descriptions are the highest-leverage lines in any skill repo.
