# Command-center skills

Leader-only skills. They operate *on* the fleet rather than within a project, so installing them on other boxes is pointless at best and dangerous at worst.

The admin repo's `scripts/install.sh` links entries marked `leader` in `skills.manifest` only when run as `FLEET_LEADER=1 scripts/install.sh`.

- `ccusage-fleet` — aggregates Claude and Codex usage across local and SSH-connected boxes (uses `npx ccusage-fleet`).
- `provision-box` — points an agent at `HOW_TO_SET_UP_A_BOX.md` to bring a new machine up to standard. Runs from the leader.
