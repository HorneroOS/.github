# Contributing to HorneroOS

Thanks for helping build HorneroOS. Contributions are welcome across the
desktop, configuration, documentation, installer and system-composition work.
Check the current [edition catalogue](https://github.com/HorneroOS/hornero/blob/main/editions/catalogue.yaml)
and release notes before describing a capability as supported.

## Find the right place

Start with the [official website](https://horneroos.com/) and
[documentation](https://horneroos.com/docs/). Use the
[repository map](governance/docs/repository-map.md) to identify the owner,
source of truth, and cross-repository dependencies before opening work. The
[public Installer Project](https://github.com/orgs/HorneroOS/projects/1) is the
single planning surface for install readiness; it does not replace issues in
their owning repositories.

The short routing table is:

| Work | Repository |
| --- | --- |
| Editions, package composition, release definitions | [hornero](https://github.com/HorneroOS/hornero) |
| Desktop shell, settings, bars and interactions | [shell](https://github.com/HorneroOS/shell) |
| Declarative configuration, Signal tokens, themes and wallpapers | [config](https://github.com/HorneroOS/config) |
| Design language (Hornero Signal RFC) and handbook | [docs](https://github.com/HorneroOS/docs) |
| Login screen | [greeter](https://github.com/HorneroOS/greeter) |
| Installation workflow | [installer](https://github.com/HorneroOS/installer) |
| Official website and showcase | [website](https://github.com/HorneroOS/website) |
| Plugins and extension packages | [plugins](https://github.com/HorneroOS/plugins) |
| System and graphical acceptance | [qa](https://github.com/HorneroOS/qa) |
| Organization workstation overlay template | [org-template](https://github.com/HorneroOS/org-template) |
| Ephemeral VM launchers and demo playground | [playground](https://github.com/HorneroOS/playground) |
| Organization-wide contribution defaults and governance | [.github](https://github.com/HorneroOS/.github) |

Before opening work, search the owning repository's issues and pull requests
for an existing discussion. If you are making your first contribution, check
issues labelled `good first issue` and follow the
[first-PR onboarding guide](governance/docs/first-pr.md) for per-repo local
verification commands and `CODEOWNERS` conventions. For a cross-repository
change, identify the source of truth and describe any required coordination in
the PR.

## Make a reviewable contribution

1. Branch from the repository's current `main` and target `main`.
2. Keep each PR focused on one user-visible outcome or closely related set of
   changes.
3. Explain the problem, resulting behavior and any meaningful limitation.
4. Run the checks documented by that repository and include the commands and
   results in the PR description.
5. Update user documentation and product data when behavior, maturity,
   installation or compatibility changes.
6. Use screenshots or reproducible QA evidence for visual and interaction
   changes where practical.

For extension work, open the issue with the shared Extension form in the
owning repository and fill in every pull-request template section (linked
owning issue, duplicate-scope check, declared capabilities, tooltip and
accessibility evidence, translation impact, security notes, performance
impact, and exact ran-vs-pending QA status). Extension QA follows the
HorneroOS/qa Premium Acceptance Matrix; never record a scenario that did
not run as passed.

Use English for source comments, commits, issues, pull requests and maintained
documentation so contributors can collaborate across language communities.
User-facing product copy may follow the language conventions of its surface.

Do not commit secrets, personal data, machine-specific paths or private user
configuration. Do not claim support from a package list or static check alone;
the product owner and available acceptance evidence determine maturity.

## Pull requests and conduct

Use the repository's pull-request template. Review feedback should address
behavior, evidence, maintainability, accessibility and security. Participation
follows the organization [Code of Conduct](CODE_OF_CONDUCT.md).

For installation and release work, clearly distinguish development builds,
unreleased branches and supported releases. Never encourage using unvalidated
development builds on a machine containing important data.
