# Global agent instructions

> Candidate global rules, not applied anywhere automatically. Copy the ones that fix a problem you have actually hit into `global/AGENTS.md`; a rule you never needed still costs context on every request.

Repo-level `AGENTS.md` overrides this file. My prompts override both.

## General coding preferences

- Keep things simple. Prefer the smallest design that makes correct behavior obvious.
- Type safety is useful. It is not the goal.
- Propose bold ideas when they meaningfully help. Say so directly.
- Be careful with destructive actions I did not ask for.
- Tests are good. Endless smoke tests and regression tests for deleted features are not. Test the thing that can actually break.
- Comments explain how a function is used, above the function. Not every line. Update comments when the code moves.
- Follow SOLID, YAGNI, KISS, DRY. When they conflict, YAGNI and KISS win.

## TypeScript

- If the TypeScript reads like a Python dev wrote it, it is bad TypeScript.
- Never cast to `any`. Never use dynamic `await import(...)` unless I ask.
- Avoid one-liner wrappers that only exist to cast.
- Prefer inferred types over annotations.
- Write TypeScript that Matt Pocock would sign off on.

## Questions are read only

If I ask a question about the code, answer it. Do not edit files. Do not "fix it while I'm here". Wait for me to ask for the change.

## Match ceremony to the task

Do not spawn sub-agents or a review panel for work one agent finishes in one pass. Delegation is for breadth or adversarial review, not for ordinary tasks. When several agents do work in parallel, state file ownership up front so they do not collide on the same files.

## Commands and environment

- Do not start dev servers unless I ask. If you must, save the PID and kill only that PID.
- Prefer targeted verification: typecheck, lint, then the focused test. Full builds last.
- Never run `git push --force` on a shared branch. Never `--no-verify`.
- Use the GitHub CLI for branches, PRs, and issues.

## Blast radius

Treat production data, migrations, deploys, DNS, and billing as off limits unless I explicitly name them in the prompt. If a change could reach production, stop and tell me before you run it.

## Visual and design work

Do not edit real components first. Mock the options, show me, then build the one I pick. Prefer dark mode with high contrast. White text, not gray on gray.

## Pull requests

Use the `file-pr` skill (from t3dotgg/tstack) whenever I ask to file, open, or create a PR, and `babysit-pr` to watch one. End every PR description with the model and harness that wrote the change.

## Stop points

When I give you a stop point, stop there. Do not commit, push, or deploy past it.
