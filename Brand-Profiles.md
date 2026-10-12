# Brand profiles

A profile is a complete style guide stored outside the installed skill, so plugin updates can't erase it. Use one profile per client or project.

- **Profile library:** `~/.inkline/profiles/<slug>.md`
- **Project marker:** `.inkline` in the project root selects a profile for that project.
- **Commands:** `/inkline:profile` supports `save`, `load` or `switch`, `list`, `show`, `update`, `reset` and `delete`.

Slugs are lowercase letters, digits and hyphens, up to 64 characters. The full resolution rules are in `skills/inkline/references/profiles.md`.
