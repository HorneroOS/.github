# Org defaults

This repository ([`HorneroOS/.github`](https://github.com/HorneroOS/.github))
provides organization-wide defaults that every HorneroOS repository inherits
automatically unless it defines its own file of the same kind.

## What is provided

- **Issue forms** (`.github/ISSUE_TEMPLATE/`): four structured
  forms — `bug-report.yml`, `feature-request.yml`, `documentation.yml`, and
  `task-maintenance.yml` —
  plus `config.yml` with `blank_issues_enabled: false` and contact links to
  Discussions, documentation, the contributing guide, and the security
  policy.
- **Pull request template** (`.github/PULL_REQUEST_TEMPLATE.md`): a slim
  4-section default — `Summary`, `Verification`, `Risk / Breaking Changes`,
  and `Linked Issue` — paired with conventional titles (`type(scope): subject`,
  at most 100 characters).
- **Label taxonomy** (`governance/labels.yml`): the canonical `type:*`,
  `area:*` (including `area:extensions`), `status:*`, and `priority:*`
  labels. Small on purpose.
- **Native issue types**: the forms assign organization-level `Bug`,
  `Feature`, or `Task` types. Docs and maintenance work use `Task`; labels
  remain useful for cross-repository automation and filtering.
- **Additive label sync** (`governance/label-sync/` + the `label-sync`
  workflow): creates missing canonical labels and refreshes
  descriptions/colors; never deletes repository-specific labels.

## Cross-repo label sync (thin callers)

The canonical taxonomy is defined once here. Every maintained
repository runs it through a thin caller of the reusable workflow
`.github/workflows/label-sync-reusable.yml`, using its own
`GITHUB_TOKEN` (`issues: write`) — no cross-repo PAT anywhere:

```yaml
name: label-sync

on:
  schedule:
    - cron: '17 3 * * 1'  # weekly convergence; dispatch manually for immediacy
  workflow_dispatch:
    inputs:
      dry-run:
        description: 'Preview without writing'
        required: false
        default: false
        type: boolean

jobs:
  sync:
    # yamllint disable rule:line-length
    uses: HorneroOS/.github/.github/workflows/label-sync-reusable.yml@<full-SHA>  # governance-vX.Y
    # yamllint enable rule:line-length
    with:
      engine-ref: <same-full-SHA>
      dry-run: ${{ inputs.dry-run }}
    permissions:
      contents: read
      issues: write
```

Propagation is pull-based: taxonomy edits converge everywhere within a
week, or immediately via manual dispatch. Every maintained repository,
including the provisional installer, uses the same thin caller. The
installer is not excluded from shared governance; its maintainers retain
ownership of installer behavior and release decisions.

## Conventions

- English everywhere: code, issues, PRs, docs.
- Conventional commits / PR titles (`type: subject`, at most 100
  characters).
- Focused PRs: one concern per PR, small reviewable diffs.
- Merge only green, where ownership permits. Shared issue forms and additive
  label sync apply to the installer repository just as they do elsewhere.

## PR governance engine

The deterministic Danger PR-governance engine (`governance/danger/`,
TypeScript, reusable `workflow_call` in
`.github/workflows/pr-governance.yml`, pinned by SHA) runs on pull
requests across adopting repositories. Fork PRs write findings to
`GITHUB_STEP_SUMMARY` so they never fail with `403` on read-only tokens.

## Package GitHub Releases

The reusable `.github/workflows/pkg-release.yml` workflow (`workflow_call`,
pinned by SHA) pairs with `pkg/<pkgname>-v<version>` AUR publishing jobs so
every published AUR tag also gets an idempotent GitHub Release with generated
release notes and a direct AUR package link.
