# First-PR & Contributor Onboarding Guide

This guide gives first-time contributors a concrete entry ramp: how starter
issues are marked, how to run local checks per repository, and how review
ownership (`CODEOWNERS`) works across HorneroOS.

## Good-first-issue practice

HorneroOS marks approachable starter tasks using **existing labels only** — no
separate taxonomy change is required:

- **`good first issue`** (GitHub's built-in label, preserved by additive
  `label-sync` across every repository) marks self-contained issues with clear
  acceptance criteria and no hardware/VM or credential blockers.
- Pair it with the canonical labels from [`../labels.yml`](../labels.yml):
  - one **`type:*`** label (`type:feature`, `type:bug`, `type:docs`, or
    `type:maintenance`),
  - one **`area:*`** label when relevant, and
  - **`priority:low`** or **`priority:medium`**.

Before adding `good first issue`, maintainers verify that the issue can be
implemented and verified with the repository's normal CI checks (no physical
hardware, unreleased secrets, or multi-repo lockstep required).

## Per-repo first-PR path

Every repository uses conventional PR titles (`type(scope): subject`, max 100
chars), the shared 4-section PR template (`Summary`, `Verification`,
`Risk / Breaking Changes`, `Linked Issue`), and SHA-pinned external GitHub
Actions. Run the lightweight local check for the repository you touch before
opening a PR, then verify all GitHub Actions checks on your PR turn green:

| Repository | Starter scope | Lightweight local check | Authoritative CI workflow |
| --- | --- | --- | --- |
| [`hornero`](https://github.com/HorneroOS/hornero) | `horneroctl` CLI, manifests, edition catalogue | `python3 scripts/check-manifests.py && python3 scripts/check-pins.py` | `composition-ci.yml`, `horneroctl-ci.yml` |
| [`shell`](https://github.com/HorneroOS/shell) | QML shell surfaces, Control Center, unit tests | `python3 -m pytest tests/test_<area>.py -q` | `ci.yml`, `PR governance` |
| [`config`](https://github.com/HorneroOS/config) | Signal themes, desktop defaults, templates | `scripts/validate.sh` / `python3 tests/test_signal_render.py` | `config-ci` (`ci.yml`) |
| [`plugins`](https://github.com/HorneroOS/plugins) | PluginKit QML extensions & manifests | `python3 scripts/validate_plugins.py && python3 scripts/gen_catalog.py --check` | `validate.yml` |
| [`greeter`](https://github.com/HorneroOS/greeter) | SDDM & `greetd` QML login screens | `python3 -m pytest tests/ -q` | `ci.yml`, `qml.yml`, `greetd.yml` |
| [`installer`](https://github.com/HorneroOS/installer) | Calamares configs, Archiso scripts | `python3 scripts/check-signal-lock.py && bash -n scripts/*.sh` | `installer-config.yml` |
| [`docs`](https://github.com/HorneroOS/docs) | User handbook, RFCs, ES translations | `python3 scripts/check-horneroctl-refs.py && python3 scripts/check-i18n-links.py` | `lint.yml` |
| [`website`](https://github.com/HorneroOS/website) | Astro showcase, product data, web docs | `npm run data:check && npm run check:truth && npm run check:i18n` | `build.yml`, `lint.yml` |
| [`qa`](https://github.com/HorneroOS/qa) | Acceptance scenarios, vision/matrix checks | `uv run --locked hornero-qa matrix --check` | `ci.yml` |
| [`org-template`](https://github.com/HorneroOS/org-template) | Org overlay manifests, policies, `onboard.sh` | `shellcheck scripts/onboard.sh && pytest -v` | `ci.yml` |
| [`playground`](https://github.com/HorneroOS/playground) | VM launchers, demo overlays, IaC | `ruff check . && pytest -q` | `ci.yml` |
| [`.github`](https://github.com/HorneroOS/.github) | Org defaults, labels, Danger governance | `python3 scripts/check-org-yaml.py && bash scripts/check-action-pins.sh` | `governance-ci.yml` |

> **Resource safety note:** Heavy C++/QML/V/ISO builds (`hornero`, `shell`,
> `installer`, full `qa` suites) run in GitHub Actions CI rather than on
> constrained laptops.

## Troubleshooting local checks

Common snags when running the checks above for the first time. None of these
fixes needs `sudo` pip installs or host-wide overrides.

### GitHub CLI (`gh`) authentication and scopes

```sh
gh auth status
```

Opening PRs and pushing needs the `repo` scope; reading or editing GitHub
Projects needs `project`. If a scope is missing, add it without logging out:

```sh
gh auth refresh -s repo -s project
```

If `gh auth status` reports no login, run `gh auth login` first.

### Python checks (`PyYAML`, `pytest`)

`scripts/check-org-yaml.py` needs PyYAML, and several repositories use
`pytest`. On distributions that mark the system Python as externally managed
(PEP 668, for example Arch Linux), `pip install` outside an environment fails
with `externally-managed-environment`. Do not work around this with
`--break-system-packages`; use one of these instead:

```sh
# Option 1: virtual environment
python3 -m venv .venv && . .venv/bin/activate
pip install pyyaml pytest

# Option 2: uv
uv venv && . .venv/bin/activate
uv pip install pyyaml pytest

# Option 3: distribution packages (Arch Linux)
sudo pacman -S python-yaml python-pytest
```

Keep the virtual environment (`.venv/`) out of your commits.

### Node.js version

The label-sync tooling requires Node.js 22 or newer (`"node": ">=22"`), and
`governance/danger/` pins an exact version in its `.nvmrc`. A mismatch shows up
as `npm ci` engine warnings or TypeScript build errors. Check and align it:

```sh
node --version
cat governance/danger/.nvmrc
fnm install && fnm use   # run inside the directory that has the .nvmrc
```

### `shellcheck` is not installed

Repositories such as `org-template` run `shellcheck` locally. Install it with
your package manager (`sudo pacman -S shellcheck`, `sudo apt install shellcheck`
or `brew install shellcheck`), then re-run the check. If you cannot install it,
CI runs the same check on your PR.

## `CODEOWNERS` ownership convention

GitHub does **not** inherit `.github/CODEOWNERS` from `HorneroOS/.github` into
other organization repositories (unlike `CONTRIBUTING.md`, `ISSUE_TEMPLATE/`,
and `PULL_REQUEST_TEMPLATE.md`).

- **Recorded decision:** Principal maintainer `@ulises-jeremias` is the default
  reviewer across all product repositories. `HorneroOS/.github` ships
  [`.github/CODEOWNERS`](../../.github/CODEOWNERS) for governance automation;
  individual product repositories may add `.github/CODEOWNERS` only when
  domain co-maintainers opt into scoped paths (to avoid noisy redundant review
  assignments on single-maintainer repositories).
- When adding a per-repo `.github/CODEOWNERS`, start with:

  ```text
  * @ulises-jeremias
  ```
