# Troubleshooting

The doctor (`/inkline:doctor`) runs read-only checks and prints a pass, warn or fail for each one. It never installs anything.

| Check | Fails when | Fix |
|---|---|---|
| Python runtime | No Python found, or below 3.10 | Install Python 3.10 or newer. |
| Playwright (PNG export) | Missing. This is a warning, not a failure. | `pip install playwright` then `python -m playwright install chromium`. SVG export still works without it. |
| Skill location | `SKILL.md` can't be found | Re-install or update Inkline. Don't run the doctor from inside the repo. |
| Path quoting (Windows) | Paths contain spaces and examples omit quotes | Wrap the path in double quotes. |

Common problems:

- **New command doesn't show up:** start a new Claude Code session after installing the plugin.
- **Skill appears twice:** you installed through two routes. Remove one (see [Install](Install)).
- **Can't clone the repo:** log in with `gh auth login`, since the repo is private.
- **Signing errors while committing (maintainers):** the SSH signing key needs a touch. Retry and touch the key when prompted.
