# Install

Install through one route per agent. Mixing routes makes the agent see the skill twice. The full step-by-step guide, with checks, is in [`docs/getting-started.md`](https://github.com/sriinnu/inkline/blob/main/docs/getting-started.md).

| Agent | Command | Commands you get |
|---|---|---|
| **Claude Code** | `claude plugin marketplace add sriinnu/inkline` then `claude plugin install inkline@inkline` | `/inkline:export-diagram`, `/inkline:import-*`, `/inkline:profile`, `/inkline:doctor`, `/inkline:from-repo` |
| **Codex** | `codex plugin marketplace add sriinnu/inkline` then `codex plugin add inkline@inkline` | Skill only; ask in chat |
| **Pi** | `pi install git:github.com/sriinnu/inkline` | `/export-diagram`, `/import-mermaid`, `/import-drawio`, `/import-excalidraw`, `/profile`, `/doctor` |
| **OpenChamber / OpenCode** | `python scripts/install-skill.py opencode` | Skill only |
| **ribhu** | `/skills add sriinnu/inkline --skill inkline` inside ribhu | `/inkline-export`, `/inkline-import-*`, `/inkline-profile`, `/inkline-doctor` |
| **Other (Cursor, Cline, ...)** | `python scripts/install-skill.py agents` | Skill only |

## After installing

- **Claude Code:** `claude plugin list` should show `inkline@inkline` as enabled. Start a **new session** before running any command.
- **Checks:** run the doctor (`/inkline:doctor`, `/doctor` or `/inkline-doctor`).
- **Copy installs:** `install-skill.py` copies by default. Add `--link` to link a checkout so edits apply live, and `--uninstall` to remove.

## Update

| Agent | Update |
|---|---|
| Claude Code | `claude plugin marketplace update inkline`, then `claude plugin update inkline@inkline` |
| Codex | `codex plugin marketplace upgrade inkline` |
| Pi | `pi update git:github.com/sriinnu/inkline` |
| OpenChamber / OpenCode | `git pull` in the clone, then rerun `python scripts/install-skill.py opencode` (not needed with `--link`) |
| ribhu | `git pull`, rerun `python scripts/install-skill.py ribhu`, then `/skills allow inkline` |

Start a new agent session after any update.
