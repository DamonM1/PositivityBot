# GCP Compliance Framework

A CSPM configuration-detection standard for Google Cloud Platform: **161 rules** in 8 categories, each with an ID, severity, description and remediation guidance.

| I want to... | Go to |
|---|---|
| Get a high-level view of the framework | [docs/OVERVIEW.md](docs/OVERVIEW.md) |
| Look up a rule ID | [docs/POLICY_INDEX.md](docs/POLICY_INDEX.md) or [docs/policy_index.csv](docs/policy_index.csv) |
| Read full rule detail and remediation | [framework/framework.json](framework/framework.json) |
| See what changed between versions | [CHANGELOG.md](CHANGELOG.md) |
| Propose a change | [CONTRIBUTING.md](CONTRIBUTING.md) |

## Repository layout

```
framework/framework.json    SOURCE OF TRUTH. The only content file edited by hand.
docs/                       GENERATED from the JSON. Never edit by hand.
scripts/                    validate.py, generate_docs.py, diff_versions.py
VERSION                     Current version (MAJOR.MINOR.PATCH)
CHANGELOG.md                Human-written release notes
.github/                    CODEOWNERS, templates, CI and release workflows
```

## Versioning

Semantic versioning, applied to the framework:

- **MAJOR**: breaking changes (rule removed or re-IDed, change that will cause many new failures)
- **MINOR**: new rules or backward-compatible additions
- **PATCH**: fixes and wording changes that do not change a rule's intent

Each release is a Git tag (`v1.0.0`) with the JSON and generated docs attached on the Releases page. Past versions can always be retrieved with `git show v1.0.0:framework/framework.json`.

## Working locally

```bash
python scripts/validate.py          # check the JSON
python scripts/generate_docs.py     # rebuild docs/ after editing the JSON
```

Python 3.9+ and the standard library only. ## How rules and categories work

- A category must contain one or more sub-categories; sub-categories hold rules.
- A rule is identified by its UUID `id`. The **same rule can appear in several categories** (copy the identical rule object into each place). Totals, `ruleCount` and the index count each rule **once**.
- A shared rule must have identical content everywhere, and may not appear twice in the same sub-category. The validator enforces this.
- Keep a rule's UUID unchanged for its lifetime and do not reuse a `shortId` for a different rule.
