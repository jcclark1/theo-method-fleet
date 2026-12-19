# How to set up a box

Authoritative runbook for the fleet. Read `boxes/machines.json` before changing a machine, and update this file when the shared baseline changes.

All skills and global instructions come from the parent `admin` repo. The fleet repo (this one, at `admin/vendor/jcclark1-theo-method-fleet`) supplies the inventory, this runbook, and the leader-only skills.

## Before provisioning

1. Confirm the target host and that non-interactive key-based SSH works: `ssh -o BatchMode=yes <host> true`.
2. Decide whether this is a new machine or a repair of an existing inventory entry. Preserve working machine-specific choices.
3. Confirm the role, platform, harness, shell, sudo availability, and that Tailscale works.

## Target state

- Stable hostname and SSH alias; Tailscale/MagicDNS.
- Public-key SSH that works with `BatchMode=yes`.
- `git`, `node`/`npx`, `gh` (authenticated), and the harness (Claude Code) authenticated on the machine itself.
- The `admin` repo cloned with submodules (private; needs `gh auth login` or a deploy key).

## Skills and shared configuration

1. `git clone --recurse-submodules https://github.com/jcclark1/admin ~/admin`
2. Run `~/admin/scripts/install.sh`. This links every skill in `skills.manifest` and the files in `global/` into `~/.agents/skills` and `~/.claude`.
3. On the leader only, run `FLEET_LEADER=1 ~/admin/scripts/install.sh` so the leader-only skills (`ccusage-fleet`, `provision-box`) are linked. Never install them on other boxes.
4. If the script warns about real directories or files, keep them unless the user says to replace them; `--force` deletes real skill directories and backs up global files as `.bak`.
5. To update a box later: `cd ~/admin && git pull --recurse-submodules && scripts/install.sh`.

## Registration

1. Add or update the machine in `boxes/machines.json`.
2. Confirm `ccusage-fleet` includes the host.
3. Record the exact remote `ccusage` invocation. A login-shell runtime manager may require `zsh -lic` or the target's equivalent.

## Completion

Verify SSH, the harness, installed skill names (`ls ~/.claude/skills`), and one `ccusage-fleet` query. Report what was installed, what was preserved or skipped, and any authentication the user must finish.
