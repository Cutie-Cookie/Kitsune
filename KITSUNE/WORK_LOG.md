# Work log

Chronological record of project work. This file records technical actions only; it intentionally excludes private personal information and unrelated conversation.

## 2026-12-05 — Initial Kitsune identity pass

### Repository baseline inspected

- Repository: `Cutie-Cookie/Kitsune`.
- Source branch: `dev`.
- Baseline head: `ac935ccff5268d12894d96795ab8e706aaca9f87` (`161.0.1`).
- Gecko source revision pinned by `scripts/versions.sh`: `33d569888c777e03a147c8318550602589eca55d`.
- Gecko version recorded by `scripts/versions.sh`: `161.0.1`.
- Confirmed source acquisition is handled through `scripts/get_sources.sh`; the Git repository does not store the complete Gecko source/toolchain tree.

### Branches

- Created `kitsune/plan` from `dev` at baseline `ac935ccff5268d12894d96795ab8e706aaca9f87`.
- `dev` remains the source/integration branch; `kitsune/plan` is the durable planning/history branch.

### Source changes

Commit `c60094aeee107439124ce9d3230486ce706b5d25` — `feat: establish Kitsune app identity`.

Updated 16 paths:

- Replaced `README.md` with a Kitsune project overview and upstream attribution.
- Updated `patches/gecko-overlay/ironfox/ironfox.configure` with Kitsune app IDs, vendor/support/repository/release destinations, and Kitsune help strings.
- Updated `scripts/env_common.sh` release/nightly display-name values.
- Updated `configs/mozconfigs/branding/common.mozconfig` distribution, vendor, and source-repository metadata.
- Updated release and nightly branding mozconfigs for Kitsune labels/remoting names and disabled the inherited in-app updater.
- Extended `patches/fenix-ironfox-branding.patch` to change the real downloaded Fenix Gradle application ID/channel suffixes and use the Kitsune shared-user ID.
- Updated the registered patch description in `scripts/patches.yaml`.
- Updated stable/nightly Gecko `configure.sh`, `brand.properties`, and `brand.ftl` English branding.
- Re-keyed `templates/updates.json` and `templates/updates-nightly.json` to Kitsune package IDs and proposed Kitsune GitHub release asset URLs.

Commit `0df9b15d24171c67e0f35c63e83b6d958b7a54a1` — `fix: correct Kitsune package patch hunk`.

Follow-up corrections:

- Corrected the release `applicationIdSuffix` deletion hunk coordinate in `patches/fenix-ironfox-branding.patch`.
- Updated remaining branding comments in `patches/gecko-overlay/ironfox/ironfox.configure` to say Kitsune.

### Package identity chosen

- Release: `dev.kitsune.browser`.
- Nightly: `dev.kitsune.browser.nightly`.
- Debug: `dev.kitsune.browser.debug`.
- Beta: `dev.kitsune.browser.beta`.
- Shared user: `dev.kitsune.browser.sharedID`.

### Important implementation details

- The base `applicationId` in the pinned Fenix Gradle source is `org.mozilla`; the patch changes it to `dev.kitsune.browser`.
- The Fenix release suffix `.firefox` is removed; nightly uses `.nightly`; debug uses `.debug`; beta uses `.beta`.
- Release/nightly build configuration sets the corresponding `IRONFOX_APP_ID` constant to match the Fenix package IDs.
- Both release and nightly mozconfigs disable the inherited IronFox updater. The proposed update URLs are not live until release automation and signed artifacts exist.
- Internal `IRONFOX_*` variables, `IFConstants`, `org.ironfoxoss.core`, `browser.ironfox.*` preference names, and overlay directory names remain unchanged intentionally.

### Validation record

- Confirmed the GitHub fork and the GitHub IronFox mirror had matching `161.0.1` baseline revision before modifications.
- Read back the updated `dev` files and confirmed the new package IDs appear in the Gecko configuration and update-manifest keys.
- No Android APK/AAB build was run.
- No Gecko source download, prebuild, Gradle compilation, device install, or runtime test was run.
- The Fenix patch still requires application against a fresh copy of the exact pinned Gecko/Fenix source during the next authorized validation pass.

### Risks and follow-up

- Package namespace availability is not verified; confirm before publishing.
- Update-manifest GitHub asset paths are planned conventions, not a working updater.
- Launcher/app artwork, translated strings, and inherited service domains need review.
- Review shared-user ID behavior and decide whether it should remain.

## Ongoing log format

For every future session, add a dated section with: branch/head before work, objective, files inspected, exact files changed, commit SHA(s), decisions, tests/commands actually executed, outcomes, risks, and links or source references where useful. Never include secrets or private personal details.
## 2026-12-05 — Planning notebook publication and consistency checks

Planning commit `ce98d2cfd4c28dafae19975c7906a703dec5b608` — `docs: add Kitsune project notebook`.

- Added 11 project documents under `KITSUNE/` covering project plan, identity, architecture, decisions, file map, service audit, standing rules, testing, roadmap, and work history.
- The planning commit merges the current `dev` head `0df9b15d24171c67e0f35c63e83b6d958b7a54a1` into `kitsune/plan`, preserving the branch's creation history and bringing the current source snapshot into the planning branch.

### Static consistency checks performed

- Compared all seven new Fenix `app/build.gradle` patch hunks against the exact pinned upstream source file at Gecko commit `33d569888c777e03a147c8318550602589eca55d`; all old-side lines matched and the resulting package-ID lines were consistent.
- Confirmed the resulting release ID is `dev.kitsune.browser`, nightly suffix is `.nightly`, and the old `.firefox` release suffix is absent from the patched result.
- Substituted representative values for template placeholders and parsed both update templates as JSON; both parsed and their top-level IDs matched the Kitsune release/nightly IDs.
- Confirmed the Fenix branding patch is registered in `scripts/patches.yaml` with the Kitsune description.

These are static source-content checks. They do not prove the full patch stack applies, the Gecko configuration compiles, the Android app builds, or runtime behavior is correct.

### Build status

No APK/AAB build, full source acquisition, prebuild, Gradle compilation, device installation, or runtime test was performed.
### Additional implementation note

- `scripts/env_common.sh` contains an upstream warning against direct edits. The `IRONFOX_NAME` display variable is computed as a read-only value after `env_override.sh` is sourced, so the override file cannot change it. The two release/nightly values were changed directly as a narrow documented exception because `scripts/prebuild-if.sh` consumes them for user-visible name substitutions.
- Planning notebook content and validation additions were published in plan commits `ce98d2cfd4c28dafae19975c7906a703dec5b608` and `20080450691c837f7fa6e88370055cb697e7e296`.