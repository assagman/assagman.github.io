# assagman.github.io

Personal static site served at `https://assagman.github.io/`.

## Deployment

Pushes to `master` touching `index.html` or `.github/workflows/pages.yml`
deploy via GitHub Actions (`actions/deploy-pages`), staging only `index.html`
into `_site/` so repository tooling and hooks are never published.

Prerequisite in GitHub repository settings: **Settings -> Pages -> Source**
must be set to **GitHub Actions** (`build_type: workflow`).

## Development & Git Hooks

Run once after cloning to activate the repository's `.githooks/`:

```sh
./scripts/setup-hooks
```

Hooks enforce `.githooks/GIT_CONVENTION.md` (Conventional Commits with a
body, single `Signed-off-by`, and signed commits via `git commit -S`). Required
local tools: `gitleaks`, `markdownlint-cli2` (plus `node`), `yamllint`,
`taplo`, `actionlint`, `zizmor`, `osv-scanner` (when lockfiles exist),
`semgrep` (on scripts/`.cjs`), `bandit` (on Python), `lizard` (on
`.cjs`/code), and `jscpd`. Never bypass hooks with `--no-verify`.
