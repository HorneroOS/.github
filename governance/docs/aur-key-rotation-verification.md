# Post-Rotation AUR Key Verification Runbook

This runbook pairs with [HorneroOS/.github#9](https://github.com/HorneroOS/.github/issues/9)
and [HorneroOS/.github#20](https://github.com/HorneroOS/.github/issues/20) to
verify cleanly—using **name-only secret metadata**, GitHub Actions run status,
and public AUR git/cgit state—that rotating `AUR_SSH_PRIVATE_KEY` succeeded
across every AUR-publishing repository before retiring the old key.

**Never** print, echo, export, or log secret values during verification.

## Covered repositories & workflows

| Repository | Workflow | AUR package(s) |
| --- | --- | --- |
| `HorneroOS/hornero` | `.github/workflows/release.yml` | `horneroctl-bin` |
| `HorneroOS/shell` | `.github/workflows/aur-publish.yml` | `hornero-shell` |
| `HorneroOS/config` | `.github/workflows/aur-publish.yml` | `hornero-config` |
| `HorneroOS/greeter` | `.github/workflows/aur-publish.yml` | `hornero-greeter` |
| `HorneroOS/greeter` | `.github/workflows/aur-publish-greetd.yml` | `hornero-greeter-greetd` |

## Step 1 — Name-only secret timestamp audit (local maintainer shell)

Confirm `AUR_SSH_PRIVATE_KEY` was updated after the rotation timestamp across
all four publishing repositories (metadata only; never reads secret values):

```bash
for repo in hornero shell config greeter; do
  echo "=== HorneroOS/$repo ==="
  gh secret list -R "HorneroOS/$repo" --json name,updatedAt \
    --jq '.[] | select(.name | startswith("AUR_"))'
done
```

## Step 2 — Dispatch `verify-aur-publish` workflow

After cutting the first post-rotation tag/release on each repository (or after
a live publish run completes), dispatch
[`.github/workflows/verify-aur-publish.yml`](../../.github/workflows/verify-aur-publish.yml)
with the optional `since` ISO-8601 rotation timestamp (for example
`2026-12-10T00:00:00Z`):

```bash
gh workflow run verify-aur-publish.yml -R HorneroOS/.github \
  -f repo=all \
  -f since="2026-12-10T00:00:00Z"
```

The workflow writes a summary table to `$GITHUB_STEP_SUMMARY` checking:
1. Each publishing workflow's latest run completed with `conclusion == "success"`
   (and `updated_at >= since` when `since` is supplied).
2. Each AUR package's `https://aur.archlinux.org/<pkg>.git` `HEAD` resolves and
   `.SRCINFO` returns valid `pkgver`/`pkgrel`.

## Step 3 — Evidence template for closing `#9` & `#20`

Attach the generated `$GITHUB_STEP_SUMMARY` table (workflow run URLs + AUR
`HEAD` SHAs + `pkgver-pkgrel`) to both `#9` and `#20` before removing the old
SSH public key from the AUR account.
