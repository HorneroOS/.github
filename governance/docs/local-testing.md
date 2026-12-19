# Local testing

Validate the org defaults before pushing.

If a command below fails because of `gh` scopes, a Python environment or a
Node.js version mismatch, see
[Troubleshooting local checks](first-pr.md#troubleshooting-local-checks).

## YAML parses

```sh
python3 -c "
import glob, yaml
for f in glob.glob('.github/ISSUE_TEMPLATE/*.yml') + ['governance/labels.yml', '.github/workflows/label-sync.yml']:
    yaml.safe_load(open(f))
    print('ok', f)
"
```

## Form labels and native issue types

```sh
cd governance/label-sync
npm ci
npm run validate
```

This rebuilds the TypeScript validator (`tsc`, strict) and checks that
every label referenced by the four issue forms exists in
`governance/labels.yml`. It also locks the intended organization issue type
for each form: `Bug` for bug reports, `Feature` for feature requests, and
`Task` for documentation and maintenance work. The type names must match the
native issue types configured for the HorneroOS organization.

## TypeScript tooling

```sh
cd governance/label-sync
npm ci
npm run check   # strict tsc --noEmit
npm run build   # emit to dist/
```

## Markdown lint (when available)

```sh
markdownlint '**/*.md'
```

Keep lines reasonably short, use fenced code blocks with language tags,
and keep headings ordered.

## Label sync dry run (no writes)

```sh
cd governance/label-sync
GITHUB_TOKEN=<token> GITHUB_REPOSITORY=HorneroOS/.github \
  DRY_RUN=1 npm run sync
```

The real workflow (`.github/workflows/label-sync.yml`) runs the same
commands with `issues: write` permission and no `DRY_RUN`. It is
additive: creates and updates only, never deletes.

## Inheritance-trap check

```sh
ls .github/ISSUE_TEMPLATE  # only HorneroOS/.github should have one
```

No other HorneroOS repository should contain an `ISSUE_TEMPLATE`
directory (see `inheritance-trap.md`).
