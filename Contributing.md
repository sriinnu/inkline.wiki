# Contributing

## Checks

One command runs every check. CI runs the same command on every pull request and every push to `main`.

```bash
python scripts/run-all.py            # every verify, test and lint script
python scripts/run-all.py -k sankey  # only checks whose name contains "sankey"
python scripts/run-all.py --list     # what would run, with arguments
claude plugin validate .
```

Checks that need Playwright are skipped, and reported as skipped, when it is not installed. A new check script that needs arguments must be added to `ARGS` in `run-all.py`, or the runner fails it.

Routing accuracy is measured on frozen request sets in `scripts/fixtures/`. `pick-type-blind2.json` and `pick-type-blind3.json` are the honest scores: never tune keywords on them. The routing test reports top-1 accuracy, the low-confidence rate, precision when confident, and top-3 for each set.

## Rules

- **Edit the catalog, then rebuild.** Change keywords in `skills/inkline/references/catalog.json`, then run `python scripts/build-catalog.py`. The generated `catalog.md` must stay in sync (the `--check` above fails otherwise).
- **SKILL.md stays under 40,000 bytes.** It is a router. Move detail into `references/`. Never cut the frontmatter description, because it decides when the skill loads. See [ADR 0004](Architecture-Decisions).
- **Versions are bumped on main after merge,** never in the pull request itself. See [ADR 0009](Architecture-Decisions).
- **Adding a visual type** needs a new layout, not only new content. The full list of files is in [`AGENTS.md`](https://github.com/sriinnu/inkline/blob/main/AGENTS.md). A new behaviour on an existing layout is a semantic pattern.
- **Versions move together.** SKILL.md metadata, both plugin manifests and the newest CHANGELOG release must match; `verify-docs-sync.py` fails otherwise.
- **Commits are signed.** `main` requires signed commits and blocks force pushes. Don't add co-author trailers.

## Known gap

`scripts/verify-docs-sync.py` enforces the description, link, font and version rules from [ADR 0004](Architecture-Decisions). It does not yet re-implement the grid rule or the type-ramp font-size rule that ADR's 2026-09-27 amendment describes. Check those by hand when you change `layout-budget.md` or the type ramp.
