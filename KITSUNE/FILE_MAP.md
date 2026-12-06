# Source change map

All paths below are source files on `dev`, not files in this planning folder. Internal directory and patch filenames still say `ironfox` because those are inherited source-layout paths.

## Current code changes

| Path | Change |
| --- | --- |
| `README.md` | Replaced the IronFox project landing page with a Kitsune overview, package IDs, source/build explanation, attribution, and links to the planning branch. |
| `patches/gecko-overlay/ironfox/ironfox.configure` | Set release/nightly app-ID constants, Kitsune vendor/support/repository/release destinations, Kitsune help text, and a non-IronFox updater fallback. |
| `scripts/env_common.sh` | Changed the computed release/nightly display names to Kitsune and Kitsune Nightly. |
| `configs/mozconfigs/branding/common.mozconfig` | Changed distribution ID, vendor, and source-repository metadata to Kitsune/GitHub. |
| `configs/mozconfigs/branding/ironfox.mozconfig` | Changed visible release app name/remoting name to Kitsune and disabled the inherited updater. |
| `configs/mozconfigs/branding/ironfox-nightly.mozconfig` | Changed visible nightly app name/remoting name to Kitsune Nightly and disabled the inherited updater. |
| `patches/fenix-ironfox-branding.patch` | Added the actual Fenix Gradle package-ID/channel-suffix changes and changed the Fenix shared-user namespace to Kitsune. |
| `scripts/patches.yaml` | Updated the registry entry so the Fenix branding/package-identity patch describes its Kitsune purpose. |
| `patches/gecko-overlay/ironfox/branding/ironfox/configure.sh` | Changed stable Gecko display/remoting names to Kitsune. |
| `patches/gecko-overlay/ironfox/branding/ironfox-nightly/configure.sh` | Changed nightly Gecko display/remoting names to Kitsune Nightly. |
| `patches/gecko-overlay/ironfox/branding/ironfox/locales/en-US/brand.properties` | Changed stable English brand strings to Kitsune. |
| `patches/gecko-overlay/ironfox/branding/ironfox-nightly/locales/en-US/brand.properties` | Changed nightly English brand strings to Kitsune Nightly. |
| `patches/gecko-overlay/ironfox/branding/ironfox/locales/en-US/brand.ftl` | Changed stable English Gecko brand/vendor strings to Kitsune. |
| `patches/gecko-overlay/ironfox/branding/ironfox-nightly/locales/en-US/brand.ftl` | Changed nightly English Gecko brand/vendor strings to Kitsune. |
| `templates/updates.json` | Changed the release manifest key and proposed asset URLs to `dev.kitsune.browser` and Kitsune GitHub Releases paths. |
| `templates/updates-nightly.json` | Changed the nightly manifest key and proposed asset URLs to `dev.kitsune.browser.nightly` and Kitsune GitHub Releases paths. |

## Source identity mapping

| Purpose | Value |
| --- | --- |
| Release Android application ID | `dev.kitsune.browser` |
| Nightly Android application ID | `dev.kitsune.browser.nightly` |
| Debug Android application ID | `dev.kitsune.browser.debug` |
| Beta Android application ID | `dev.kitsune.browser.beta` |
| Shared-user ID value | `dev.kitsune.browser.sharedID` |
| Release display name | `Kitsune` |
| Nightly display name | `Kitsune Nightly` |
| Vendor | `Kitsune` |
| Release manifest key | `dev.kitsune.browser` |
| Nightly manifest key | `dev.kitsune.browser.nightly` |

## Follow-up areas not changed by this identity pass

- Launcher/adaptive/notification icons and splash artwork still need to be migrated to the Kitsune asset set.
- Localized onboarding strings outside the English Gecko brand resources need a careful translation sweep.
- `configs/phoenix/ironfox.cfg` has inherited preference names and IronFox service references that require a separate service audit.
- Inherited internal namespaces and paths remain unchanged intentionally.

## Launcher and notification icon implementation

| Path | Change |
| --- | --- |
| scripts/prebuild-if.sh | Removes upstream default launcher foreground/monochrome and status-logo resources before applying the overlay; removes per-channel foreground vectors and legacy launcher WebPs; normalizes ic_launcher_background to #010101 for main, debug, nightly, and beta; removes the release round-icon WebP fallback too. |
| patches/fenix-overlay/app/src/main/res/drawable-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher_foreground.png | Density-qualified transparent Kitsune launcher foreground derived from app.png. |
| patches/fenix-overlay/app/src/main/res/drawable-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher_monochrome.png | Matching all-white alpha silhouette used as the Android themed-icon layer. |
| patches/fenix-overlay/app/src/main/res/drawable-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_status_logo.png | Square density-qualified small-notification glyph derived from notification.png, matching Fenix's existing R.drawable.ic_status_logo references. |
| patches/fenix-overlay/app/src/{debug,release,nightly,beta}/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher.png and ic_launcher_round.png | Legacy/default and round launcher PNG fallbacks for all four channel source sets. |
| patches/fenix-overlay/app/src/release/res/values/ic_launcher_background.xml | Sets stable adaptive-icon background to #010101. |
| patches/fenix-overlay/app/src/release/res/values/ic_launcher_private_background.xml | Sets the private launcher background to #010101. |
| patches/fenix-overlay/app/src/main/java/org/mozilla/fenix/iconpicker/AppIcon.kt | Uses the Kitsune foreground for the default icon preview in Fenix's app-icon picker. |

Root upload inputs app.png and notification.png are removed after resource integration. The old unused ic_ironfox_status_logo.xml overlay was removed; the source's actual notification resource is ic_status_logo.

### Remaining visual assets

- Alternative icon-picker options still include inherited upstream icon designs and need a separate choice/rebrand pass.
- Splash-screen and onboarding illustrations, about-screen artwork, and store artwork are not all replaced by this integration.
- Verify mask compatibility and rendered sizes on actual launchers/devices before release.


### Private-tab shortcut coverage

- Added patches/fenix-overlay/app/src/main/res/mipmap-anydpi-v26/ic_launcher_private_round.xml, referencing the shared Kitsune foreground, monochrome layer, and #010101 background.
- Added ic_launcher_private_round.png legacy fallback resources under main/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}.
- Updated release ic_launcher_private.xml and ic_launcher_private_round.xml adaptive resources to reuse the Kitsune icon layers.
- Extended scripts/prebuild-if.sh to remove the inherited main private foreground/background vector drawables before applying the overlay.
- Removed the unused release private foreground vector and private background color overlay; the private shortcut now shares the exact standard launcher layers.


- Added debug adaptive launcher resources at patches/fenix-overlay/app/src/debug/res/mipmap-anydpi-v26/ic_launcher.xml and ic_launcher_round.xml, both declaring the monochrome layer as well as the shared Kitsune foreground/background.


### Adaptive icon API qualifier correction

- Moved the debug adaptive icon XML files from `mipmap-anydpi` to `mipmap-anydpi-v26` so Android 8.0/API 26 and newer select adaptive-icon XML while pre-26 devices continue to use density-qualified PNG fallbacks.
- Moved the main private-tab shortcut adaptive icon XML to `mipmap-anydpi-v26` for the same compatibility reason.
- The XML contents and resource references are unchanged; only resource qualifiers/paths changed.


### Private-browsing notification glyph

| Path | Change |
| --- | --- |
| `patches/a-c-overlay/components/ui/icons/src/main/res/drawable/mozac_ic_private_mode_fill_24.xml` | Overrides the exact Android Components drawable referenced by Fenix's persistent private-browsing notification, using a 24dp bitmap-backed layer-list. |
| `patches/a-c-overlay/components/ui/icons/src/main/res/drawable-nodpi/kitsune_private_notification_source.png` | Original 1254×1254 RGBA privacy artwork, moved from the uploaded repository-root `privacy(0).png` input. |
| `privacy(0).png` | Removed from repository root after moving the source into the A-C overlay. |

The resource name remains `mozac_ic_private_mode_fill_24`; no Kotlin notification code or notification behavior is changed.


## Android release signing (generated outside Git)

| File / identifier | Purpose |
| --- | --- |
| `kitsune-release-signing.p12` | PKCS12 release keystore generated outside the repository; never commit it. |
| `kitsune-release-signing.p12.base64.txt` | Base64 representation for a future CI secret; never commit it. |
| `kitsune-release` | Private-key alias inside the keystore. |
| `KITSUNE_ANDROID_KEYSTORE_BASE64` | Reserved GitHub Actions secret name for encoded keystore data. |
| `KITSUNE_ANDROID_KEYSTORE_PASSWORD` | Reserved GitHub Actions secret name for the PKCS12 password. |
| `KITSUNE_ANDROID_KEY_ALIAS` | Reserved GitHub Actions secret name for the alias. |
| `KITSUNE_ANDROID_KEY_PASSWORD` | Reserved GitHub Actions secret name for the private-key password (same value as PKCS12 password). |

The keystore and its Base64 representation are generated deliverables, not repository files. The credentials file is a sensitive local handoff and must also stay out of Git. No secret values belong in this file map.


### Signing implementation follow-up

| Path | Purpose |
| --- | --- |
| `scripts/sign.sh` | APK signing now explicitly passes `--ks-type='PKCS12'` to Android `apksigner` for the Kitsune PKCS12 release keystore (source commit `2f76e36eb7ab490a5f29cf94db10152f4c8b5977`). This is not yet build- or signature-verified. |


### First-party build automation

| Path | Purpose |
| --- | --- |
| `.github/workflows/kitsune-arm64-build.yml` | First-party GitHub Actions workflow for a signed release APK targeting `arm64-v8a`. Handles temporary PKCS12 secret material, prebuild/build, signer fingerprint verification, and seven-day artifact upload. Requires at least 45 GiB free runner disk and currently needs manual dispatch if the API-created workflow commit does not trigger automatically. |


- Updated `.github/workflows/kitsune-arm64-build.yml` in commit `f02c60789df134fab4517ce7e133a4f67350c9ab`: requires `KITSUNE_SAFE_BROWSING_API_KEY`, creates a mode-600 temporary key file for `IRONFOX_SB_GAPI_KEY_FILE`, and restores host runner ownership of the bind-mounted workspace after Docker exits.


- Updated `.github/workflows/kitsune-arm64-build.yml` in commit `4e4f779fd949c11c409943eb03020cc2ec511d0d` to pass `IRONFOX_ROOT=/app` into the Docker container, ensuring inherited build scripts use the bind-mounted workspace path rather than a runner-host path.


- Updated `.github/workflows/kitsune-arm64-build.yml` in commit `3198fb5f3923c2b32d42cc115895ad97b734af8a` to explicitly set `IRONFOX_BUILD=/app/build` inside Docker, alongside `IRONFOX_ROOT=/app`.


## Gecko build-system compatibility patch

- `patches/gecko-mozconfig-loader-bash.patch` — changes the pinned Gecko `python/mozbuild/mozbuild/mozconfig_loader` shebang from `/bin/sh` to `/bin/bash`. The loader uses Bash-specific syntax; Mozilla documented this exact shebang mismatch in Bugzilla 1018588.
- `scripts/patches.yaml` registers the patch in the Build System category. It is validated and applied by the existing Gecko `prepare_firefox` patch flow.


### Gecko mozconfig shell invocation correction

- `patches/gecko-mozconfig-loader-bash.patch` now updates both `python/mozbuild/mozbuild/mozconfig.py` (the Python caller selects Bash on non-Windows platforms while preserving Windows/MSYS `sh`) and `python/mozbuild/mozbuild/mozconfig_loader` (Bash shebang). Source commit: `ac17ac8c5b6fa00db0dc0ec60fbe5dca673d54ab`.
- The patch is registered in `scripts/patches.yaml`. The earlier shebang-only form was insufficient because the Python caller explicitly invoked `sh mozconfig_loader`, bypassing the shebang.


### Gecko patch context correction

- Run #20 exposed that the pinned Gecko `mozconfig.py` has `env = sanitize_shell_env(os.environ)`; an earlier patch hunk incorrectly expected `env = dict(os.environ)`.
- The patch now uses a minimal one-line hunk changing only the shell selection, plus the loader shebang. Source commit: `19d030e807923b96328978938afe1e4117e1df5a`.

| `scripts/prebuild-if.sh` | Corrected the Gecko `mobile/android/moz.configure` vendor rewrite from inherited `IronFox OSS` to `Kitsune`, matching the project mozconfig and overlay configuration and preventing conflicting configure implications. |

| `patches/microg-localize-maven.patch` | Adds the Google-hosted Maven Central mirror ahead of the standard Central repository for GmsCore buildscript and subproject dependencies; keeps the original repositories as fallbacks. |


### microG Maven mirror patch correction

- `patches/microg-localize-maven.patch` — adds `mavenLocal()` and the Google Cloud Storage Maven Central mirror ahead of `mavenCentral()` in both GmsCore buildscript and subproject repositories. Corrected unified-diff hunk counts in source commit `05a053ae4f76b4bf07379941bb559a40b8a47efc`; original Maven Central and Google repositories remain as fallbacks.


| `.github/workflows/kitsune-arm64-build.yml` | Adds a trusted-branch Gradle user-home cache, timed source/prebuild/ARM64 build stages, failure-only build-log artifact, and a strict APK check that rejects native ABIs other than `arm64-v8a`. Commits `74c01c1f9e9a40567295485bf660f735661dc9eb` and `bdf4c70d03ac746493106077493f0ee2c9529019`. |


- Workflow concurrency is configured with `cancel-in-progress: true`, so new commits supersede stale ARM64 builds instead of allowing multiple expensive revisions to run concurrently. Source commit `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`.


## CI runner-interruption response — 2026-12-05

- `.github/workflows/kitsune-arm64-build.yml` — split the single long source/prebuild/build/sign operation into distinct source acquisition, prebuild, compile/sign, and APK verification steps sharing one persistent Fedora container. Applies Docker limits of 3 CPUs, 12 GiB RAM, and 14 GiB RAM+swap; caches actual Gradle/Cargo dependency directories; collects Docker/host diagnostics; retains ARM64-only ABI and release-certificate checks.


## 2026-12-06 — Gecko link memory cap

- `configs/mozconfigs/build.mozconfig` — added `mk_add_options MOZ_PARALLEL_BUILD=2` to align Mozilla's job count with the 12 GiB Docker memory budget on the standard GitHub runner. Full release optimization and hardening flags are unchanged.

## 2026-12-06 — Android non-PGO LTO and runner memory correction

| Path | Change |
| --- | --- |
| `scripts/env_common.sh` | Removed `-flto=full` from the default compiler flags. The default retains `-DNDEBUG`, `-O3`, stack-clash protection, stack protector, zero-initialized automatic variables, and `-fwrapv`. |
| `configs/mozconfigs/build.mozconfig` | Removed forced `--enable-lto=full` and `MOZ_LTO=full`. Keeps `-O3 -ftree-vectorize`, Rust optimization, `MOZ_PARALLEL_BUILD=2`, hardening, and stripping. LTO remains off until a real PGO profile-use pipeline is implemented and validated. |
| `.github/workflows/kitsune-arm64-build.yml` | Restored container memory limits to 12 GiB RAM / 14 GiB combined memory+swap after removing the memory-intensive non-PGO Full LTO link, preserving hosted-runner headroom. |
