# Kitsune

**A privacy-focused Android browser built on the IronFox and Mozilla Firefox for Android codebase.**

Kitsune is an independent Android browser project. It keeps the existing Gecko browser engine, GeckoView Android integration, and the hardening foundation inherited from IronFox. It does not attempt to create a new browser engine.

Kitsune's purpose is to develop a distinct browser identity and product on top of that proven source foundation while preserving upstream security work and attribution.

## Project status

Kitsune is under active development. The build and release infrastructure is being separated from IronFox. The package identity below is the initial Kitsune identity; check namespace availability before a public release.

- **Release package ID:** `dev.kitsune.browser`
- **Nightly package ID:** `dev.kitsune.browser.nightly`

Because these IDs differ from IronFox's package IDs, Kitsune installs as a separate app and does not update or replace an installed IronFox installation.

The in-app updater is disabled in the initial Kitsune configuration. The update-manifest templates describe a proposed GitHub Releases layout; they are not a live update service until matching release automation and signed artifacts exist.

## Source and architecture

Kitsune retains the upstream source architecture:

1. `scripts/get_sources.sh` downloads the pinned Firefox/Gecko sources, Android components, application services, and toolchains into `external/`.
2. `scripts/prebuild.sh` applies the project's patches and overlays to those downloaded sources.
3. `scripts/build.sh <variant>` builds the Android app for `arm`, `arm64`, `x86_64`, or `bundle`.

The downloaded engine and toolchains are intentionally not stored in this Git repository. See [the inherited architecture guide](docs/ARCHITECTURE.md) and [contribution/build instructions](CONTRIBUTING.md).

## Project planning

The Kitsune project records its plans, architecture notes, decisions, work history, testing guidance, and standing rules in the `kitsune/plan` branch, under `KITSUNE/`.

Start with [KITSUNE/README.md](https://github.com/Cutie-Cookie/Kitsune/blob/kitsune/plan/KITSUNE/README.md).

## Upstream attribution

Kitsune is derived from [IronFox](https://github.com/ironfox-oss/IronFox), which builds on Mozilla Firefox for Android, Gecko/GeckoView, and the earlier Mull Browser project. The upstream project and Mozilla retain their respective copyrights and trademarks. Kitsune is not an official Mozilla product and is not affiliated with or endorsed by Mozilla.

Please preserve upstream license notices and attributions when modifying or redistributing code. See [COPYING.txt](COPYING.txt) and [LICENSES.md](LICENSES.md).

## Repository

- [Kitsune source repository](https://github.com/Cutie-Cookie/Kitsune)
- [Upstream IronFox source](https://github.com/ironfox-oss/IronFox)
- [Firefox for Android / Gecko source](https://github.com/mozilla-firefox/firefox)
- [Kitsune planning branch](https://github.com/Cutie-Cookie/Kitsune/tree/kitsune/plan/KITSUNE)