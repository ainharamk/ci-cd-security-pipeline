# CI/CD Security Pipeline

Reusable GitHub Actions workflow for the three checks I want on every repo:
static analysis, dependency vulnerability scanning, and secret scanning.
Written once, called from each repo instead of copy-pasting the same YAML
everywhere and having it drift.

Currently used by [entra-id-attack-surface-mapper](https://github.com/ainharamk/entra-id-attack-surface-mapper).
Meant to be reusable across whatever else I push, not tied to that repo.

## The three jobs

- **bandit** - static analysis, fails only on high-severity findings
  (`--severity-level high`). Bandit's own severity scoring already separates
  "worth a glance" from "this is a real bug pattern," so only the latter
  blocks the build.
- **pip-audit** - dependency scan, fails on any confirmed advisory. There's
  no severity filter here because pip-audit only reports published CVEs/GHSAs
  against pinned versions in the first place - nothing heuristic to filter out.
- **gitleaks** - secret scan, fails on any hit, full git history. A leaked
  secret doesn't have a "low severity" version.

They run as separate jobs so one failing doesn't bury the other two in the
Actions log.

## Using it elsewhere

```yaml
# .github/workflows/security.yml
name: Security Gate

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  security-gate:
    uses: ainharamk/ci-cd-security-pipeline/.github/workflows/reusable-security-gate.yml@main
    with:
      python-version: "3.12"
      bandit-fail-severity: high
    secrets: inherit
```

Full version with a weekly cron in [`examples/consumer-workflow.yml`](examples/consumer-workflow.yml).

If a repo has a path that's a false positive for gitleaks (fixture data that
looks like a secret), copy [`examples/gitleaks.toml`](examples/gitleaks.toml)
to `.gitleaks.toml` at its root - gitleaks picks it up on its own.

## Inputs

- `python-version` (default `3.12`)
- `working-directory` (default `.`) - for repos where the package isn't at root
- `bandit-fail-severity` (default `high`) - `low` / `medium` / `high`
- `bandit-exclude` (default empty) - extra paths beyond `.venv,venv,tests,build,dist`

## Checking it works before trusting it as a required check

```bash
pip install bandit pip-audit
bandit -r . --severity-level high -x .venv,tests
pip-audit -r requirements.txt

brew install gitleaks
gitleaks detect --source . --verbose
```

Ran all three against entra-id-attack-surface-mapper before wiring the
workflow in - clean (0 high bandit findings, no known vulns, no leaks).

## Not done yet

- SARIF output to the GitHub Security tab instead of just the Actions log.
- Non-Python static analysis (semgrep or similar) for repos that aren't
  pure Python - everything I've got right now is.
