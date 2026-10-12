# Contributing

## Checks

Run these from the repo root before you open a pull request.

```bash
python scripts/verify-contrast.py
python scripts/lint-skin.py --all --baseline
python scripts/test-pick-type.py
python scripts/build-catalog.py --check
python scripts/verify-doctor.py
python scripts/verify-motion.py --shipped
python scripts/verify-semantic-motion.py
claude plugin validate .
```

Routing accuracy is measured on frozen request sets in `scripts/fixtures/`. Never tune routing on `pick-type-blind2.json`. It is the honest score.

## Rules

- **Edit the catalog, then rebuild.** Change keywords in `skills/inkline/references/catalog.json`, then run `python scripts/build-catalog.py`. The generated `catalog.md` must stay in sync (the `--check` above fails otherwise).
- **SKILL.md stays under 40,000 bytes.** It is a router. Move detail into `references/`. Never cut the frontmatter description, because it decides when the skill loads. See [ADR 0004](Architecture-Decisions).
- **Versions are bumped on main after merge,** never in the pull request itself. See [ADR 0009](Architecture-Decisions).
- **Adding a visual type** needs a `type-<name>.md` reference, an example HTML file, a catalog entry, and a description update in SKILL.md. Copy an existing type as a starting point.
- **Commits are signed.** Don't add co-author trailers.

## Known gap

[ADR 0004](Architecture-Decisions) names `scripts/verify-docs-sync.py` as the check that the SKILL.md description names every visual type. That script is not in the repo. Check the description by hand when you add a type until the script exists.
