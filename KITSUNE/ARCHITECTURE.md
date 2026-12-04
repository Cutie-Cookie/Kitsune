# Repository architecture

## Core design

Kitsune retains the original IronFox build architecture. The Git repository contains the build scripts, configuration, patches, and overlay files. Firefox/Gecko sources, Android Components, Application Services, Glean sources, and toolchains are downloaded at pinned revisions into an ignored `external/` directory.

That is intentional: the checked-in repository is not a complete local copy of the Gecko engine. `scripts/get_sources.sh` retrieves the pinned upstream sources. There is no requirement or plan to create a replacement engine.

## Important repository paths

| Path | Purpose |
| --- | --- |
| `scripts/` | Source acquisition, environment setup, patch application, build, lint, and CI helpers |
| `configs/mozconfigs/` | Mozilla/Gecko and Android build configuration, including release/nightly branding |
| `configs/phoenix/` | Phoenix browser preference and policy configuration |
| `patches/` | Patch files and overlay trees applied to downloaded source repositories |
| `patches/fenix-overlay/` | Fenix/Firefox-for-Android source overlay |
| `patches/gecko-overlay/` | Gecko/GeckoView and shared Android core overlay |
| `patches/a-c-overlay/` | Android Components overlay |
| `patches/a-s-overlay/` | Application Services overlay |
| `templates/` | Generated release and nightly update-manifest templates |
| `external/` | Downloaded external source trees and toolchains; not version-controlled |
| `build/` | Build/cache working data; not version-controlled |
| `outputs/` | Generated APK/AAB/AAR outputs; not version-controlled |

## Source lifecycle

1. `./scripts/get_sources.sh` downloads the pinned sources and toolchains.
2. `./scripts/prebuild.sh` applies patches, overlays, and required source preparation.
3. `./scripts/build.sh arm64` or another supported variant performs the build.

Important: run prebuild once against a fresh source tree. The preparation process changes downloaded sources in place; do not rerun it against an already prepared tree. Re-fetch a clean source tree when you need to start preparation again.

## Build variants

- `arm` — 32-bit ARM APK.
- `arm64` — 64-bit ARM APK.
- `x86_64` — x86_64 APK.
- `bundle` — Android App Bundle and packaged APK outputs.

The upstream contribution guide estimates roughly 50 GB of free disk space per build variant due to source downloads, toolchains, and caches. Docker or Podman through `./scripts/run-container.sh` is the recommended isolated build path.

## Patch/overlay approach

Prefer overlays for replacement or added files. Keep patches focused on the smallest required source changes. Avoid broad `sed` substitutions except when there is no maintainable alternative. Register patches in `scripts/patches.yaml` so their purpose and effect are recorded.

## CI and repository hosting

The upstream project identifies GitLab as its canonical development home and mirrors source to GitHub. This fork is being worked through its GitHub repository. The inherited GitLab CI configuration and upstream publishing jobs are not a Kitsune release pipeline. The fork's contributor pipelines do not provide the official large-runner Android release build.

GitHub Actions, release automation, signing, update-manifest hosting, and artifact publication need an intentional Kitsune implementation. Do not assume the inherited IronFox CI can publish Kitsune.

## Security boundary

Never commit signing keys, keystores, passwords, tokens, or build credentials. Keep build outputs and external source trees out of source control.