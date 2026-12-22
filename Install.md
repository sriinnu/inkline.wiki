# Install

## One command for every agent

```bash
curl -fsSL https://raw.githubusercontent.com/sriinnu/inkline/main/scripts/install.py | python3 - install
```

On Windows PowerShell:

```powershell
irm https://raw.githubusercontent.com/sriinnu/inkline/main/scripts/install.py | python - install
```

From a clone, `scripts/install.py` takes the same words:

```bash
python3 scripts/install.py                 # status: which agents you have, where Inkline is installed
python3 scripts/install.py install         # install into every agent it finds
python3 scripts/install.py install claude agents
python3 scripts/install.py update          # update everywhere Inkline is installed
python3 scripts/install.py uninstall pi
python3 scripts/install.py install --dry-run
```

An agent that is only an editor extension, such as Cline, is not found automatically: name it, `install cline`.

It installs each agent through that agent's own route, listed below, so later updates work the normal way. The shared `~/.agents/skills` folder is installed when one of the agents that reads it is found, and it then serves Codex, OpenCode and Qwen Code too. It is skipped when Codex, Pi or OpenCode already has Inkline, because they would load it twice (`--force` overrides). For ribhu, run `/skills allow inkline` inside ribhu afterwards.

## Per-agent routes

Install through one route per agent. Mixing routes makes the agent see the skill twice. The full step-by-step guide, with checks, is in [`docs/getting-started.md`](https://github.com/sriinnu/inkline/blob/main/docs/getting-started.md).

| Agent | Command | Commands you get |
|---|---|---|
| **Claude Code** | `claude plugin marketplace add sriinnu/inkline` then `claude plugin install inkline@inkline` | `/inkline:export-diagram`, `/inkline:import-*`, `/inkline:profile`, `/inkline:doctor`, `/inkline:from-repo` |
| **Codex** | `codex plugin marketplace add sriinnu/inkline` then `codex plugin add inkline@inkline` | Skill only; ask in chat |
| **Pi** | `pi install git:github.com/sriinnu/inkline` | `/export-diagram`, `/import-mermaid`, `/import-drawio`, `/import-excalidraw`, `/profile`, `/doctor` |
| **OpenChamber / OpenCode** | `python scripts/install-skill.py opencode` | Skill only |
| **ribhu** | `/skills add sriinnu/inkline --skill inkline` inside ribhu | `/inkline-export`, `/inkline-import-*`, `/inkline-profile`, `/inkline-doctor` |
| **Kiro, Qwen Code, Cline** | `python scripts/install.py install kiro` (or `qwen`, `cline`) | Skill only |
| **Everything that reads `~/.agents/skills`** | `python scripts/install.py install agents` | Skill only |

## Agents that share one folder

Gemini CLI, GitHub Copilot, Cursor, Windsurf, Roo, Kilo, Factory Droid, Goose, Zed, Junie, Augment and Amp, plus Codex, OpenCode, Pi and Qwen Code, all read `~/.agents/skills`. One install there covers all of them:

```bash
python3 scripts/install.py install agents
```

Without Python, the `skills` CLI installs the skill folder: `npx skills add sriinnu/inkline -g -s inkline`. Import and export still need Python 3.10+.

## Any other agent, or one project

Inkline is a plain folder with a `SKILL.md`. Copy `skills/inkline` into the agent's own skills folder, or into `.agents/skills/` of one repository. If the agent only has a rules file such as `AGENTS.md`, add a line that tells it to read `SKILL.md` when you ask for a diagram. Steps: [any other agent](https://github.com/sriinnu/inkline/blob/main/docs/getting-started.md#any-other-agent), [one project only](https://github.com/sriinnu/inkline/blob/main/docs/getting-started.md#one-project-only).

## claude.ai (chat and Cowork)

claude.ai cannot install from GitHub, so upload the skill as a zip:

1. From a clone, run `python scripts/package-skill.py`. It writes `dist/inkline-skill.zip` (under the 200-file upload limit).
2. In claude.ai, open **Settings → Capabilities → Skills** and upload the zip as a new skill. One upload covers chat and Cowork.
3. Start a new chat and ask for a diagram. There are no slash commands, and exports that need Playwright (PNG, PDF, carousel) do not run there.

**To update:** `git pull`, rebuild the zip, then remove the old **inkline** skill and upload the new zip.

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
| Kiro, Qwen Code, Cline, shared folder | `python3 scripts/install.py update` |
| ribhu | `git pull`, rerun `python scripts/install-skill.py ribhu`, then `/skills allow inkline` |
| claude.ai | `git pull`, `python scripts/package-skill.py`, then remove **inkline** and upload the new zip in **Settings → Capabilities → Skills** |

Start a new agent session after any update.
