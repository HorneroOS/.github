# HorneroOS

**An Arch-based workstation operating-system family — Desktop · Studio ·
Gaming — with a visual language of its own: Hornero Signal.**

HorneroOS grows from more than eight years of Linux work: the real setup of
[Ulises Jeremias](https://github.com/ulises-jeremias), continuously used,
tested and refined on personal systems before the current AI OS wave. HorneroOS
turns that experience into a reproducible product. Ulises is the project's
principal maintainer. [Panda Foss](https://github.com/PandaFoss) contributes to
HorneroOS and is one of the maintainers of
[Anarchy Linux](https://gitlab.com/anarchyinstaller/installer); both are part of
the [HorneroOS organization](https://github.com/HorneroOS). Read more about the
project's [roots and design history](https://horneroos.com/roots/).

<p align="center">
  <img src="https://www.horneroos.com/captures/cap-theme-05.png" alt="Empty HorneroOS desktop over a Patagonian glacial lake and peaks at sunset, dark Signal bars top and bottom, hornero bird at lower right" width="960">
  <br>
  <sub>Patagonia, a Hornero Original — real capture. Photo credit on
  <a href="https://horneroos.com/themes/">Wallpapers</a>.</sub>
</p>

<p align="center">
  <a href="https://horneroos.com/">Explore HorneroOS</a> ·
  <a href="https://horneroos.com/editions/">Editions</a> ·
  <a href="https://horneroos.com/docs/">Documentation</a> ·
  <a href="https://github.com/HorneroOS/docs/blob/main/development/rfc-0001-hornero-signal.md">Hornero Signal RFC</a> ·
  <a href="https://github.com/HorneroOS/hornero/releases">Releases</a>
</p>

HorneroOS composes the system, the desktop and the everyday tools into one
product. Every edition shares a Wayland-first desktop built around Hornero
Shell 1.6 (with Signal Flight Welcome, Hornero Apps, Hornero Companion and
38 official plugins); both **Hyprland** (default) and **Niri** are supported
compositors.

- **Desktop** — the everyday workstation for development and daily work.
- **Studio** — Desktop plus a creative toolchain: PipeWire with JACK,
  Ardour, Blender, Krita, Kdenlive and OBS Studio.
- **Gaming** — Desktop plus 32-bit Vulkan, GameMode, Gamescope and
  MangoHud.

## Hornero Signal

Hornero Signal is the design language for every first-party surface: shell,
extensions, GTK and Qt apps, terminals, lock screen, login greeter, installer
and website. Its direction is a contemporary engineering workstation from an
alternate 1990s Argentina — broadcast control rooms, oscilloscope bezels,
test cards and technical drawing sheets — executed with modern restraint.

- **Work first.** Quiet, matte chrome. Amber marks what is live or primary;
  celeste marks focus and information.
- **Instrument, not toy.** Hairline rules, small radii, segmented meters,
  tabular numerals in IBM Plex, and Hornero Glyphs for icons.
- **Legible at a glance.** Every theme passes WCAG AA contrast checks, with
  a high-contrast mode and reduced motion built in.
- **Themes own colour by default.** Signal Night (the default), Signal Day,
  Signal High Contrast and regional Hornero Originals are authored palettes;
  wallpapers do not recolour the interface unless you opt into
  [Hornero Chromatic](https://github.com/HorneroOS/docs/blob/main/development/rfc-0002-hornero-chromatic.md),
  which synthesizes contrast-checked Signal roles from a wallpaper or chosen
  colour.

Signal replaces the Material 3 design system the shell inherited. It is
defined in [RFC 0001](https://github.com/HorneroOS/docs/blob/main/development/rfc-0001-hornero-signal.md)
and the [Signal Visual Language](https://github.com/HorneroOS/docs/blob/main/development/signal-visual-language.md),
and tracked in [HorneroOS/.github#28](https://github.com/HorneroOS/.github/issues/28).
Hornero Signal is live across all supported editions and ships in
`v0.2.0-preview42` (signed live/installable ISO, preinstalled QCOW2 VM
image, and Arch/AUR packages); shell surfaces continue to evolve.

## Where the project stands

HorneroOS is daily-driven in production across multiple physical workstations
and validated on both UEFI and BIOS KVM guests. The
[edition catalogue](https://github.com/HorneroOS/hornero/blob/main/editions/catalogue.yaml)
and release notes are the source of truth for maturity.

| Product area | Current status |
| --- | --- |
| **HorneroOS Desktop** | Supported. Daily-driven on physical hardware and validated on UEFI/BIOS KVM; Hyprland (default) and Niri supported. |
| **HorneroOS Studio** | Supported. Daily-driven on physical hardware and validated on UEFI/BIOS KVM; composable pro-audio and creative toolchains. |
| **HorneroOS Gaming** | Supported. Daily-driven on physical hardware and validated on UEFI/BIOS KVM; cross-vendor Mesa/Vulkan, 32-bit compat, GameMode, Gamescope and MangoHud. |
| **Hyprland & Niri sessions** | Supported. Hyprland is the default compositor; Niri is a supported first-class session. **labwc** remains Planned. |
| **Server and Agents** | Planned. Not offered as installable editions yet. |
| **Hornero Signal & Shell** | Supported. Hornero Shell 1.6 with Signal Flight Welcome, Hornero Apps, Hornero Companion and 38 official plugins. |
| **Installation, VM & AUR** | Supported. Signed live/installable ISO (SHA-256 + GPG), preinstalled QCOW2 VM image and Arch/AUR packages, validated across physical workstations plus UEFI and BIOS KVM. |

See the [release page](https://horneroos.com/releases) and the
[installation guide](https://horneroos.com/install) before installing.
Always back up important data before modifying partitions on an existing
machine.

## Lineage and credits

Hornero Shell began as a Quickshell extraction from the maintainer's
dotfiles, whose runtime derives from
[Caelestia's shell](https://github.com/caelestia-dots/shell) by
[soramane](https://github.com/soramane). Its GPL-3.0 license and attribution
are preserved in the shell's `NOTICE`. The **Hornero Left** and **Hornero
Right** layouts are inspired by Caelestia's layout and say so. HorneroOS has
since replaced the runtime's design system, appearance pipeline and
interfaces with its own. IBM Plex (SIL OFL 1.1) and Tabler Icons (MIT) are
credited where they ship.

## Find your way around

For contribution routing and cross-repository source-of-truth boundaries,
see the [repository map](../governance/docs/repository-map.md).

For product and interface work, start with
[RFC 0001](https://github.com/HorneroOS/docs/blob/main/development/rfc-0001-hornero-signal.md)
and the [design language](https://github.com/HorneroOS/docs/blob/main/development/design-language.md)
in the docs repository (the website copy follows its pinned docs revision),
then check the [edition catalogue](https://horneroos.com/editions/) and the
[compositor capability guide](https://horneroos.com/docs/desktop/compositors/).

| Repository | What it owns |
| --- | --- |
| [hornero](https://github.com/HorneroOS/hornero) | Edition catalogue, package composition, release pins, `horneroctl` and system integration. |
| [shell](https://github.com/HorneroOS/shell) | Hornero Shell: bars, launcher, dashboard, notifications, Control Center, PluginKit and desktop interactions. |
| [config](https://github.com/HorneroOS/config) | Signal token schema and themes, desktop defaults, wallpapers, brand assets and system configuration. |
| [plugins](https://github.com/HorneroOS/plugins) | First-party shell extensions and the curated extension catalogue. |
| [greeter](https://github.com/HorneroOS/greeter) | SDDM theme and native greetd login experiences on Hornero Signal. |
| [installer](https://github.com/HorneroOS/installer) | Signed live/installable ISO, preinstalled QCOW2 VM image and Arch installation workflow. |
| [docs](https://github.com/HorneroOS/docs) | User, contributor and architecture documentation, including the design RFCs. |
| [website](https://github.com/HorneroOS/website) | The official product site, captures and documentation experience. |
| [qa](https://github.com/HorneroOS/qa) | Reproducible graphical and system acceptance evidence. |
| [org-template](https://github.com/HorneroOS/org-template) | Organization workstation overlay template: `horneroctl` app manifests, source policies, base profiles and onboarding scripts. |
| [playground](https://github.com/HorneroOS/playground) | Ephemeral VM launchers and the browser-based demo playground. |
| [.github](https://github.com/HorneroOS/.github) | Organization profile, contribution guidance and community health files. |

## Start here

- **New to HorneroOS?** Explore [the website](https://horneroos.com/) and
  [Getting Started](https://horneroos.com/docs/).
- **Choosing an edition?** Compare [Desktop, Studio and Gaming](https://horneroos.com/editions/).
- **Looking for themes or layouts?** Visit the [theme gallery](https://horneroos.com/themes/)
  and [layout guide](https://horneroos.com/layouts/). Desktop captures on
  the website predate Hornero Signal and show the previous appearance until
  Signal captures replace them.
- **Planning an installation?** Read the [installation repository](https://github.com/HorneroOS/installer)
  for the signed live/installable ISO, preinstalled QCOW2 VM image and Arch/AUR install paths.
- **Following installer development?** Use the [public HorneroOS Installer project](https://github.com/orgs/HorneroOS/projects/1)
  for ongoing acceptance work and Panda Foss's custom official installer workstream.
- **Looking for the roadmap?** Every issue lives in the [HorneroOS Roadmap](https://github.com/orgs/HorneroOS/projects/2);
  specialized boards: [Shell & Desktop](https://github.com/orgs/HorneroOS/projects/3),
  [Platform & Release](https://github.com/orgs/HorneroOS/projects/4),
  [Docs, Web & Governance](https://github.com/orgs/HorneroOS/projects/5).
- **Found a bug?** Pick a structured form at [new issue](https://github.com/HorneroOS/hornero/issues/new/choose). **An install problem?** Report it in the installer repo at [new install issue](https://github.com/HorneroOS/installer/issues/new/choose); include the ISO name, your firmware type and the step where it failed.
- **Want to help?** Read the [contribution guide](https://github.com/HorneroOS/.github/blob/main/CONTRIBUTING.md),
  find the owning repository above, then check its open issues and pull requests.

## HorneroOS for Organizations & Sponsorship

Teams can adopt shared upstream HorneroOS without maintaining a private OS fork by layering an organization overlay (Hornero Apps manifests, source policies, workspace profiles, and local PluginKit extensions) on top of standard releases. See [HorneroOS for Organizations](https://www.horneroos.com/organizations/) and the official [org-template](https://github.com/HorneroOS/org-template) repository.

HorneroOS is open source and free to use—sponsorship is completely voluntary and never required to use, deploy, or contribute to HorneroOS. If HorneroOS saves your team time or you want to support ongoing maintenance directly, you can sponsor the principal maintainer via [GitHub Sponsors](https://github.com/sponsors/ulises-jeremias).

HorneroOS is developed in the open. Contributions, careful bug reports and
thoughtful product feedback are welcome.
