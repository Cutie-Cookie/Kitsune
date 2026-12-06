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

## 2026-12-05 — Kitsune launcher and notification icon integration

### Source baseline and inputs

- Repository: Cutie-Cookie/Kitsune; source branch: dev.
- Source head when the uploaded files were first inspected: 8217b7de7e04ce11454b4f5093e99e43312929b7.
- Pinned Firefox/Fenix source used for resource-name and source-set inspection: Gecko 161.0.1, revision 33d569888c777e03a147c8318550602589eca55d.
- User-supplied root inputs on dev: app.png and notification.png, both 1254×1254.
- app.png was opaque RGB, not an alpha PNG. The image was separated into a transparent launcher foreground and a distinct background resource. The background color was fixed to the user-specified #010101; source artwork itself was not modified or redrawn.
- The artwork's extracted alpha bounds were 1149×829 px. It is centered within a 64 dp square inside Android's 108 dp adaptive-icon canvas, below the 66 dp safe zone so launcher masks do not intentionally crop the artwork.
- notification.png was RGBA. Its nontransparent bounds were x=8..1247 and y=86..1058 (1240×973 px). The output keeps the source alpha silhouette, normalizes RGB to white, trims empty space, and centers the glyph within square 24 dp canvases at each density.

### Source investigation

- Checked the exact pinned Fenix source and found the standard notification-builder resource name is R.drawable.ic_status_logo (referenced in NotificationBase.kt, PoweredByNotification.kt, NotificationManager.kt, and Core.kt). The prior ic_ironfox_status_logo.xml overlay file was not the resource used by these notification builders.
- Identified independent Fenix resource source sets: main, debug, nightly, beta, and release. The channel-specific foreground vectors, launcher WebP density fallbacks, and background colors would otherwise override or bypass a main-only artwork change.
- Checked Fenix adaptive resources: adaptive launcher XML references the foreground, background, and (where defined) monochrome resources; standard notification builders keep referring to R.drawable.ic_status_logo.
- The private-browsing persistent notification uses a separate Android Components icon and was intentionally not changed.

### Source changes and commits on dev

1. 036c5772510bf8f03ddc42c50d2ab5885a2f9c37 — feat: integrate Kitsune launcher and notification icons
   - Added density-qualified launcher foreground and Android themed monochrome PNGs under patches/fenix-overlay/app/src/main/res/drawable-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/.
   - Added density-qualified notification resources under the same main drawable density directories, using the resource name ic_status_logo.
   - Added stable release launcher background resources with #010101, including the private icon background.
   - Added the Fenix AppIcon.kt overlay with the default preview foreground changed to R.drawable.ic_launcher_foreground.
   - Updated scripts/prebuild-if.sh to remove the source notification vector and the old unused icon resource; removed the processed root input PNGs and superseded default release vector/WebP resources.
2. 6be3e6079fa77c0b4b11fd657deda5f55f690373 — fix: cover all Kitsune launcher variants and fallbacks
   - Added 40 legacy launcher fallback PNGs: default and round icons, five densities, across debug, release, nightly, and beta.
   - Extended prebuild cleanup to remove the upstream foreground vectors and legacy icon WebPs in debug/nightly/beta as well as stable release.
   - Normalized ic_launcher_background for the main, debug, nightly, and beta Fenix source sets.
3. 82aada77d95cf0dbbb40fe001c6d5ae69131ae58 — fix: correct launcher background resource substitution
   - Replaced a fragile capture-based sed replacement with a literal exact-color replacement for #010101.
4. 5e09486c40c7e41008a95dd6e6a2e39c1dea68cd — fix: keep status notification icon on square canvas
   - Replaced the initially rectangular notification outputs with square 24/36/48/72/96 px canvases. This avoids relying on Android to resize a non-square small-icon drawable; the visible glyph is centered and uses transparent vertical padding.

### Paths changed/added/removed

- Modified: scripts/prebuild-if.sh.
- Modified: patches/fenix-overlay/app/src/release/res/values/ic_launcher_background.xml and ic_launcher_private_background.xml.
- Added: patches/fenix-overlay/app/src/main/java/org/mozilla/fenix/iconpicker/AppIcon.kt.
- Added: five density variants each of ic_launcher_foreground.png, ic_launcher_monochrome.png, and ic_status_logo.png under the main Fenix overlay drawable resources.
- Added: 40 legacy launcher fallback PNG resources under patches/fenix-overlay/app/src/{debug,release,nightly,beta}/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/, both ic_launcher.png and ic_launcher_round.png.
- Removed from the processed overlay/source flow: old default launcher foreground and monochrome vector resources, the actual upstream ic_status_logo.xml (replaced by PNG density resources), the unused ic_ironfox_status_logo.xml, upstream default channel launcher WebPs/vectors, and root source inputs app.png and notification.png.

### Static validation performed

- Read back the latest dev tree and confirmed the root source PNGs are gone; five main foreground, five monochrome, and five status-logo density paths exist; ten legacy launcher resources exist in each of the four Fenix channel source sets; and the old release default WebP fallbacks are absent from the overlay.
- Re-read the prebuild script's updated block and confirmed the resource removal, per-channel fallback cleanup, and exact background-color substitution statements are present.
- Re-read the release launcher background XML and confirmed the exact value #010101.
- Read back generated PNG assets through GitHub and image inspection. The generated launcher foreground, monochrome layer, status icon, and legacy fallback resources are valid PNG assets.
- Confirmed the default app-icon preview references the new Kitsune foreground resource.
- No full source acquisition, prebuild.sh, lint, Gradle resource merge, APK/AAB build, emulator installation, or physical-device test was run. No APK was built.

### Remaining risks and next checks

- The icon resources have not been rendered on the target itel A666L or another Android 13 launcher. Verify adaptive mask behavior, themed monochrome appearance, and status-bar glyph size/contrast on device before release.
- Alternative icon-picker choices still use upstream artwork; splash/onboarding, about-screen, and store artwork still need a separate branding pass.
- Static source inspection does not prove overlay application, resource merging, or runtime behavior. Perform those checks only when source acquisition/prebuild/device validation is authorized.
- No private or personal information was added to project documentation.


### Follow-up: private-tab shortcut identity

Source commit 78c8a9f9f75b0b7ced19161e4992fd1f5d80413a — fix: use Kitsune artwork for private shortcuts too.

- Inspection of the pinned PrivateShortcutCreateManager showed that Fenix creates private-tab shortcuts with R.mipmap.ic_launcher_private_round, a separate resource from the default launcher icon.
- Added a main-source-set ic_launcher_private_round adaptive-icon overlay using the shared Kitsune foreground, monochrome layer, and #010101 background.
- Added five mipmap-density private-round PNG fallbacks for older Android resource selection.
- Updated both release private adaptive-icon XML resources to use the same Kitsune layers.
- Extended scripts/prebuild-if.sh to remove the pinned upstream main private foreground and background vectors before applying the overlay.
- Removed the old release private foreground vector and unused private background color overlay.
- This closes the separately referenced private-tab shortcut icon path at source/resource level. Runtime shortcut pinning and rendering remain untested.


### Follow-up: debug themed-icon resource consistency

Source commit 45148f1ae42a7232361d73f147f1411b9c8d20a5 — fix: add themed launcher layer to debug icons.

- Source-set review found debug has independent adaptive launcher XML resources that did not declare the monochrome layer, even though main does.
- Added debug overlays for mipmap-anydpi/ic_launcher.xml and ic_launcher_round.xml referencing the shared foreground, exact background resource, and monochrome resource.
- This aligns the debug resource path with Android 13 themed-icon handling; no device/build verification was performed.


## 2026-12-05 — Adaptive icon API qualifier correction

### Starting state

- Source branch: `dev`, head before correction: `45148f1ae42a7232361d73f147f1411b9c8d20a5`.
- Planning branch before documentation update: `kitsune/plan`, head `fd9f075b47030e9c3799a9f5f0cd77c83a87eb25`.
- Reviewed the icon integration commits and current resource tree after the earlier launcher/notification work.

### Finding and change

- Found three adaptive-icon XML resources placed under unqualified `mipmap-anydpi`: debug `ic_launcher.xml`, debug `ic_launcher_round.xml`, and main `ic_launcher_private_round.xml`.
- Android adaptive-icon XML is API 26+ functionality. Unqualified `mipmap-anydpi` is not the correct compatibility qualifier for these XML files because pre-26 resource selection should use the density-specific PNG fallbacks.
- Moved the three resources to `mipmap-anydpi-v26` without changing their XML contents. Density-qualified legacy PNG fallbacks remain in place.

### Commit

- `5ba44d13db27b6023a7d9bd14951ae1fe3643041` — `fix: scope adaptive icon XML to Android 8 and newer`.
- Changed paths: removed the three old `mipmap-anydpi` XML paths and added the corresponding `mipmap-anydpi-v26` paths.

### Validation and limits

- The source icon assets were inspected from the uploaded commit: `app.png` and `notification.png` are both 1254×1254 PNGs; the launcher source is opaque RGB and the notification source is RGBA.
- Verified density dimensions for the launcher foreground: 108, 162, 216, 324, and 432 px for mdpi through xxxhdpi. Verified the mdpi monochrome layer is 108×108, the mdpi status glyph is 24×24, and launcher fallback sizes are 48, 72, and 192 px at mdpi, hdpi, and xxxhdpi respectively.
- Inspected the pinned Fenix notification implementation and confirmed the regular notification small icon resource is `R.drawable.ic_status_logo`; the prebuild removes the upstream XML resource and the overlay supplies the same resource name as density PNGs.
- Compared adaptive icon qualifier behavior with Android's official adaptive icon documentation. The XML resources are now under the API-26 qualifier.
- No APK/AAB build, prebuild, Gradle resource merge, emulator test, or itel A666L device test was performed. Runtime launcher masking, Android 13 themed icon rendering, and status-bar sizing remain unverified.


## 2026-12-05 — Kitsune private-browsing notification icon

### Starting state

- Repository: `Cutie-Cookie/Kitsune`.
- Source branch: `dev`, head before change: `b3f3e0748842ae191a679a85e0e09fb31971276a`.
- Planning branch: `kitsune/plan`, head before documentation update: `cc0b8e9babbc51a96582e0d94c26d5eaf0936872`.
- Gecko/Fenix/Android Components source is pinned to `33d569888c777e03a147c8318550602589eca55d` (161.0.1).

### Investigation and change

- Inspected the newly uploaded root input `privacy(0).png`: 1254×1254, 8-bit RGBA PNG, 593625 bytes.
- Inspected the pinned Fenix `PrivateNotificationService.kt`. The persistent private-browsing notification calls `setSmallIcon(iconsR.drawable.mozac_ic_private_mode_fill_24)`.
- Inspected the matching pinned Android Components drawable. The resource belongs to `components/ui/icons/src/main/res/drawable/mozac_ic_private_mode_fill_24.xml`, so the change belongs in `patches/a-c-overlay`, not the Fenix overlay.
- Added a bitmap-backed layer-list at the same Android Components resource name, constrained to a 24dp square, and moved the original RGBA input into the overlay's `drawable-nodpi` folder.
- Removed the uploaded root-level `privacy(0).png` after moving it into the resource overlay.
- Left the standard notification glyph (`ic_status_logo`), launcher artwork, private shortcut artwork, Kotlin service, notification content/actions, and service lifecycle untouched.

### Source commit

- `f417b3366b1a4720d34f6ccf358fc8ef411b408c` — `feat: apply Kitsune private browsing notification icon`.

### Validation and limits

- Confirmed the exact resource reference and source path against the pinned upstream source revision.
- Confirmed the A-C overlay is applied by `prepare_ac()` after the upstream Android Components source is prepared.
- Confirmed the overlay XML and source PNG were committed, and the root input path was removed in the same source commit.
- No `get_sources.sh`, `prebuild.sh`, Gradle resource merge, lint, APK/AAB build, emulator, or physical-device test was run. No APK was built.
- The uploaded PNG is retained unchanged and scaled by the 24dp bitmap wrapper; no alpha-bound trimming or density-specific resampling was performed. Check rendered size, alpha edges, and system tint on Android 13 before release.


## 2026-12-05 — Kitsune Android release-signing identity preparation

### Starting state

- Source branch: `dev`, head `f417b3366b1a4720d34f6ccf358fc8ef411b408c`.
- Planning branch: `kitsune/plan`, head before this documentation update `666c235cb0377c3774dbd53e5bb6e12ccd9fa41e`.
- Pinned Gecko/Fenix version remains 161.0.1 at `33d569888c777e03a147c8318550602589eca55d`.

### Paths and implementation inspected

- Read `scripts/build.sh`, `scripts/sign.sh`, `scripts/env_common.sh`, and `scripts/env_ci.sh`.
- Confirmed the inherited project signs APKs after the build using Android SDK `apksigner`, and uses Bundletool for AAB-to-APKS signing.
- Confirmed the signing interface requires a keystore path, keystore-password-file path, alias, and key-password-file path. The default environment leaves these unset; CI configuration still contains IronFox-specific filesystem paths and alias `ironfox`.
- Inspected the GitHub repository root: it has `.gitlab-ci.yml` but no `.github/workflows/` directory. Therefore reserved GitHub Actions secret names will not be consumed until a first-party workflow is created.

### Generated signing material (outside Git)

- Created `kitsune-release-signing.p12` as a PKCS12 keystore, alias `kitsune-release`, RSA-4096, SHA256withRSA, 10,000-day certificate validity.
- PKCS12 uses the same password for the store and private key. Password values are intentionally excluded from this log and all project documents.
- Created a Base64 text representation for future CI secret storage and a separate local credentials handoff file. These files are deliverables outside the repository and must never be committed.
- Public certificate SHA-256 fingerprint: `DC:E4:9E:5A:0A:B9:64:3E:8C:71:E3:FB:7B:D8:C4:0E:CC:90:84:21:1B:55:D7:EC:86:3E:09:AB:B9:85:A5:38`.

### Validation actually performed

- `keytool -list` successfully opened the PKCS12 keystore with the generated password and found alias `kitsune-release` as a `PrivateKeyEntry`.
- Base64 decode round-trip compared byte-for-byte equal to the original PKCS12 keystore.
- No APK/AAB was signed. No source acquisition, prebuild, Gradle build, CI workflow, device test, or APK build was run.

### Reserved secret names documented

- `KITSUNE_ANDROID_KEYSTORE_BASE64`
- `KITSUNE_ANDROID_KEYSTORE_PASSWORD`
- `KITSUNE_ANDROID_KEY_ALIAS`
- `KITSUNE_ANDROID_KEY_PASSWORD`

These are names only. No GitHub repository secrets were created, and the current repository has no GitHub Actions workflow to consume them.

### Remaining actions and risks

- Owner must securely download and retain multiple offline backups of the keystore and credentials. Do not lose or regenerate the key after distributing a build signed with it.
- Configure GitHub repository secrets only after the files are safely backed up.
- Adapt inherited CI configuration to use Kitsune paths/alias and provide password files from secrets; do not reuse IronFox keystore paths or alias.
- Create a first-party GitHub Actions build/sign workflow before expecting GitHub secrets to participate in CI.
- Perform a controlled signing test on a non-distributed build and verify the APK certificate with `apksigner verify --print-certs` before any public release.


## 2026-12-05 — GitHub signing-secret confirmation and ARM64 build readiness review

### Starting state

- Repository: `Cutie-Cookie/Kitsune`.
- Source branch: `dev`, verified head `f417b3366b1a4720d34f6ccf358fc8ef411b408c`.
- Planning branch: `kitsune/plan`, verified head before this update `cf33fa02680343fb4cf5c28cf3c2bbb72b0cf917`.
- Pinned Gecko/Fenix source remains 161.0.1 at `33d569888c777e03a147c8318550602589eca55d`.

### User-confirmed signing configuration

- User confirmed all four GitHub Actions repository secrets are now configured: `KITSUNE_ANDROID_KEYSTORE_BASE64`, `KITSUNE_ANDROID_KEYSTORE_PASSWORD`, `KITSUNE_ANDROID_KEY_ALIAS`, and `KITSUNE_ANDROID_KEY_PASSWORD`.
- The generated keystore is PKCS12 (`.p12`), not JKS. The Base64 secret therefore contains PKCS12 bytes. The alias is `kitsune-release`.
- No secret values were requested, read, or recorded.

### Source inspection

Inspected on `dev` without modifying source files:

- `scripts/build.sh`: accepts `arm64` and invokes the signing stage after a successful Fenix build when signing is enabled.
- `scripts/sign.sh`: uses `apksigner` for APKs and Bundletool for APK sets; APK signing does not explicitly select `PKCS12` today.
- `scripts/env_common.sh`: signing is enabled only when all four inherited `IRONFOX_ANDROID_*` path/alias variables are supplied.
- `scripts/env_ci.sh`: still hardcodes IronFox keystore paths and alias `ironfox`.
- `scripts/ci-build.sh`: rejects Fenix CI builds unless the repository matches the upstream IronFox official repository; its existing secret-preparation path is therefore not reusable as-is for Kitsune.
- `.gitlab-ci.yml`: inherited pipeline includes multi-architecture GeckoView matrix and a Fenix `bundle` job; neither matches the requested ARM64-only device APK build.
- `Containerfile` and `scripts/run-container.sh`: the inherited Fedora build container is available as the recommended isolation path.
- `scripts/build-if.sh`: `arm64` maps to `arm64-v8a`; `bundle` deliberately includes `arm64-v8a`, `armeabi-v7a`, and `x86_64`.
- `KITSUNE/TESTING.md`: estimates approximately 50 GB free disk space per build variant.

### Build attempt and blocker

- The available execution container reports 30 GB total disk, has neither Docker nor Podman installed, and cannot resolve `github.com` for source acquisition.
- The repository has no `.github/workflows/` workflow. Configured secrets alone do not create a runner or trigger a build.
- The available GitHub integration exposes workflow-run inspection and rerun operations, but no workflow-dispatch operation. No first-party workflow was added or triggered during this session.
- **No source build, prebuild, APK compilation, APK signing, or device test was run.** This is an environment/infrastructure blocker, not a build failure.

### Decision and next work

- Set the default device build target to `arm64` / `arm64-v8a` only. Do not use `bundle` for the normal device APK because it is multi-ABI.
- Next engineering task: implement a first-party GitHub Actions workflow that runs on a runner with adequate free disk and time; securely decodes the PKCS12 secret into a temporary `.p12`; creates temporary password files; supplies the existing `IRONFOX_ANDROID_*` variables with alias `kitsune-release`; explicitly sets `apksigner --ks-type PKCS12`; and verifies the produced APK certificate fingerprint.
- Bundletool PKCS12 handling must be verified against the exact pinned JDK/Bundletool before attempting an AAB/APKS flow. The immediate target is the ARM64 APK, not a bundle.
- Keep all signing material outside Git and clean it from the runner after the job.


### Follow-up source change — PKCS12 APK signing selection

- Source commit `2f76e36eb7ab490a5f29cf94db10152f4c8b5977` on `dev`: `fix: select PKCS12 for Kitsune APK signing`.
- Changed `scripts/sign.sh` to pass `--ks-type='PKCS12'` to `apksigner` when signing APKs, avoiding reliance on the Java security provider's default keystore type for the generated `.p12` file.
- Read the committed file back and confirmed the argument appears between `--ks` and password arguments.
- No shellcheck, actual apksigner invocation, signed test APK, Bundletool test, or full application build was possible in this execution environment. The change is source-inspected but not runtime-validated.


## 2026-12-05 — First-party GitHub Actions ARM64 build workflow

### Starting state

- Repository: `Cutie-Cookie/Kitsune`.
- Source branch `dev` before workflow commit: `2f76e36eb7ab490a5f29cf94db10152f4c8b5977`.
- Planning branch before documentation: `d3f752ddf4b38bcb2bde662cb80d3b243b95e2de`.
- Notebook read first: `KITSUNE/README.md`, `KITSUNE/RULES.md`, and relevant decisions/testing/roadmap/work log.

### Source change

- Commit `141422c6327c48d273ec0b23e0fcfb678730cbba` on `dev`: `ci: add signed Kitsune ARM64 GitHub Actions build`.
- Added `.github/workflows/kitsune-arm64-build.yml`.
- Workflow triggers on relevant pushes to `dev` and supports manual `workflow_dispatch`.
- It uses `ubuntu-24.04`, removes unused preinstalled packages, and checks for at least 45 GiB free disk before doing any expensive work. The job timeout is six hours.
- It builds the existing `Containerfile` and runs the standard `get_sources.sh`, `prebuild.sh`, and `build.sh arm64` lifecycle inside the Fedora container. It deliberately bypasses the inherited `ci-build.sh` GitLab/official-repository restriction.
- It sets `IRONFOX_RELEASE=1` to produce the stable Kitsune package identity and uses only `arm64` / `arm64-v8a`.
- It reads the configured GitHub secrets, materializes the PKCS12 keystore and password files only inside a temporary container directory with restrictive permissions, and removes that directory on exit.
- It verifies the APK signature and compares the signer certificate SHA-256 fingerprint with the recorded Kitsune release certificate before uploading the APK as a seven-day Actions artifact. No key/password is logged or included in an artifact.

### Validation and run status

- Read the committed workflow back from `dev`.
- Parsed its YAML locally and passed both the host build-step and nested container Bash scripts through `bash -n`.
- Confirmed repository default branch is `dev`.
- Checked workflow runs for commit `141422c6327c48d273ec0b23e0fcfb678730cbba`; no `push` workflow run was returned. The GitHub integration exposes read/inspect and rerun functions but no workflow-dispatch action. API-created commits may not emit a workflow-triggering push event.
- **No workflow run has started, and no source acquisition, prebuild, APK build, APK signing, or artifact upload has occurred.**

### Next action

- If GitHub has not automatically queued the workflow, manually dispatch “Kitsune ARM64 Android build” from the Actions tab on branch `dev`.
- Monitor the runner disk check first. If it fails, use a larger/self-hosted runner with at least 45 GiB free; do not remove the preflight guard to force an undersized build.
- If build proceeds, inspect the complete logs and verify the artifact package ID, ABI, signature fingerprint, and SHA-256 before handing it over.


### First GitHub Actions run started

- After the workflow commit, GitHub Actions created run #1, ID `47456694444`, for workflow `Kitsune ARM64 Android build`.
- Run URL: `https://github.com/Cutie-Cookie/Kitsune/actions/runs/47456694444`.
- Job ID `145471823186`: `Build and sign Kitsune (arm64-v8a)`.
- Last observed status: job `in_progress`; setup and checkout succeeded; runner disk reclamation was still in progress. Container build and the actual source/prebuild/build/sign steps were pending.
- No APK result or artifact is available at this checkpoint. Continue by inspecting the run/job status and logs; only report the exact result observed.


### ARM64 workflow status update

- Follow-up poll of run `47456694444`: runner disk reclamation completed successfully, and Docker is now building the Fedora toolchain image. Source acquisition/prebuild/build/signing/artifact steps remain pending.


## 2026-12-05 — Diagnose and correct first ARM64 CI failure

### Source branch and commits

- Initial workflow commit: `141422c6327c48d273ec0b23e0fcfb678730cbba`.
- Corrective workflow commit: `37e808f47ee46fcc78963b60c84cbef4f678f9fa`.
- Follow-up trigger commit: `e1c51dfbf5149656d14494166f8059dd7908659e` (same tree as the corrective commit; no source changes).
- Workflow file: `.github/workflows/kitsune-arm64-build.yml`.

### Failure diagnosis

- First GitHub Actions run #1: `47456694444`, job `145471823186`.
- Runner disk cleanup and Fedora container image build both succeeded.
- Source acquisition downloaded and checksum-verified its dependencies, then failed when upstream source setup attempted to configure a contributor pre-commit hook.
- Exact error: `fatal: not in a git directory`, emitted immediately after `Configuring git pre-commit hook...`.
- Root cause: the workflow invoked the standard scripts without setting the inherited `IRONFOX_CI=1` flag. `scripts/env_common.sh` defaults this flag to 0; source acquisition then treated the build as a local contributor checkout and attempted to install a Git hook. The upstream hook setup is not needed in CI.
- This was an orchestration/configuration failure. Gecko acquisition/prebuild/Gradle compilation and APK signing had not started; no APK was produced.

### Corrective change

- Added `export IRONFOX_CI=1` inside the container before invoking `get_sources.sh`, `prebuild.sh`, or `build.sh`.
- This selects the inherited CI environment and skips contributor-only pre-commit hook installation without weakening build or signing checks.
- Preserved the existing build lifecycle and ARM64-only target. No Gecko source or security configuration was changed.

### Validation and current rerun

- Read the exact hook call sites in `scripts/get_sources-if.sh` and the hook command in `scripts/lint-hook.sh`; confirmed both are guarded by `IRONFOX_CI != 1`.
- Read `scripts/env_common.sh`; confirmed `IRONFOX_CI` defaults to 0 unless set before environment initialization.
- Compared the correction with upstream `scripts/ci-build.sh`, which requires CI mode.
- Corrected GitHub Actions run #2: `47457811599`, job `145475598164`.
- Run URL: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47457811599
- At the time of this documentation update, run #2 was active. Runner disk reclamation was in progress; Fedora image build, source acquisition, prebuild, compilation/signing, and artifact upload were pending.
- No APK from run #2 is yet confirmed. Continue monitoring and inspect all artifact identity/signature details before providing it.


## 2026-12-05 — Correct CI initialization strategy for GitHub Actions

### Second-run result

- Run #2: `47457811599`, job `145475598164`, failed immediately after entering the container build step.
- Exact error: `ERROR: Missing CI type! Please set 'IRONFOX_CI_TYPE'.`
- Cause: setting `IRONFOX_CI=1` activates `setup_ci()` in `scripts/env.sh`. The pinned inherited implementation only accepts `IRONFOX_CI_TYPE=gitlab` and expects GitLab-specific variables such as `CI_COMMIT_REF_NAME` and `CI_PROJECT_PATH`. Faking a GitLab environment for GitHub Actions would be incorrect and could activate unrelated CI assumptions.

### Corrective change

- Removed `export IRONFOX_CI=1` from the GitHub Actions container script.
- Before `get_sources.sh`, the workflow now creates the standard build marker:
  `mkdir -p build && touch build/set-hook`.
- Verified the two hook-install call sites in `scripts/get_sources-if.sh` explicitly skip installation when `${IRONFOX_BUILD}/set-hook` exists. This avoids contributor-only hook setup while leaving `IRONFOX_CI` at its normal local default, preserving Git functionality and avoiding GitLab-only setup.
- Updated `.github/workflows/kitsune-arm64-build.yml` in commit `ca349b5f045167c4da01f81a9c2ef132095f9203`.

### Third run

- Run #3: `47458203646`; job `145476903781`.
- URL: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47458203646
- Last checked: job active; checkout completed and runner disk reclamation was in progress. Fedora image build and the source/prebuild/compile/sign step were pending.
- No APK exists yet. Continue monitoring and diagnose any new failure before retrying.


### Third-run progress update

- Workflow commit: `ca349b5f045167c4da01f81a9c2ef132095f9203`.
- Run #3: `47458203646`, job `145476903781`.
- Run URL: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47458203646
- Runner disk reclamation completed successfully.
- Fedora toolchain container image build completed successfully.
- Combined source acquisition, prebuild, ARM64 compilation, and signing step is now in progress.
- The run has passed the two workflow-infrastructure stages. The combined build step has not yet completed; no APK or signing result is confirmed.

## 2026-12-05 — Third ARM64 CI failure and branding-validator correction

### Run and diagnosis

- Run #3: `47458203646`, job `145476903781`; terminal result: failure. Runner disk cleanup and Fedora 44 container image build succeeded. Source acquisition and prebuild completed; the combined build/sign step then stopped before compilation/signing.
- Exact fatal validation: `ERROR: IRONFOX_NAME (Kitsune) is invalid! Please ensure that IRONFOX_NAME is set to 'IronFox' or 'IronFox Nightly'.`
- The earlier `fatal: detected dubious ownership in repository at '/app'` message was emitted by a Git probe but execution continued past it; it was not the terminating error. The actual exit-1 cause was the inherited `scripts/build-if.sh` allow-list rejecting the fork's intentional `Kitsune` display name. `scripts/env_common.sh` sets that name read-only so the existing override mechanism cannot safely solve this at workflow runtime.

### Minimal correction on dev

- Commit `7dc8d5a8091083a0cd1961954cfd1a4f62cad35f` — `fix: accept Kitsune branding in build validation`.
- Changed only the `IRONFOX_NAME` validation in `scripts/build-if.sh` to accept `Kitsune` and `Kitsune Nightly` in addition to the two upstream IronFox values. No package identity, release channel, source patch, ABI, signing, or build behavior was weakened.
- Workflow trigger commit `4e1fe2ffdf23013d40ba74f5e9f51cd9728c5f4f` adds a comment documenting that compatibility and causes a fresh `dev` push workflow run. The new run must be monitored independently; run #3 cannot be considered repaired by changing its source afterward.

### Current verification status

- Run #3 has no artifact; artifact listing returned zero. No APK was produced or signed in that run.
- The next run must still complete the actual ARM64 build, `apksigner` verification, expected certificate fingerprint comparison, artifact upload, and post-download checks for package ID `dev.kitsune.browser`, sole ABI `arm64-v8a`, certificate fingerprint, and APK SHA-256.
- No signing secrets were exposed or recorded. No GitHub Release was created.


## 2026-12-05 — Safe Browsing secret wiring and runner permission recovery

### Branch baseline and source change
- Source branch baseline: `dev` at `4e1fe2ffdf23013d40ba74f5e9f51cd9728c5f4f`.
- Planning branch baseline: `kitsune/plan` at `5281126631d7dcdb3c296d1910286ddb813bad67`.
- Inspected `.github/workflows/kitsune-arm64-build.yml`, `scripts/env_common.sh`, `scripts/build-if.sh`, `scripts/env_ci.sh`, and the latest failed workflow job logs.
- Latest prior attempt: run `47460017319`, job `145485869547`; Docker-created root-owned workspace files caused host setup to fail with permission denied while creating `build/` and its ADB link.
- The preceding run `47460004534` exposed the missing Safe Browsing API-key file requirement. `scripts/build-if.sh` validates `IRONFOX_SB_GAPI_KEY_FILE` and CI must fail if it is missing. The current GitHub workflow did not yet pass the new repository secret into the container.

### Corrective workflow change
- Source commit `f02c60789df134fab4517ce7e133a4f67350c9ab` — `ci: pass Safe Browsing key and restore runner workspace permissions`.
- Updated `.github/workflows/kitsune-arm64-build.yml` to require `KITSUNE_SAFE_BROWSING_API_KEY`, pass it only through the job/container environment, write it to a mode-600 temporary file under the container's private temporary signing directory, and set `IRONFOX_SB_GAPI_KEY_FILE` to that path for the inherited build.
- Added a host-shell EXIT trap to restore runner ownership recursively after Docker exits, including on failure, so the next host step and artifact upload can access files created by the root-running build container.
- Preserved the existing `build/set-hook` behavior, pinned source acquisition, prebuild, ARM64-only build target, PKCS12 signing, certificate fingerprint verification, and artifact-only upload. Safe Browsing was not disabled.
- No secret values were read, printed, or added to Git.

### Validation and current status
- Read back the updated workflow from `dev`; confirmed the Safe Browsing secret is wired into both host and container environments, the API key file is mode 600 and stored outside the workspace, and the ownership restoration trap is present.
- This GitHub integration exposes no workflow-dispatch action. A push-triggered run must be checked for the new commit; if GitHub does not enqueue it automatically, the workflow must be manually dispatched in the Actions UI on `dev`.
- YAML/Bash syntax validation and the new run's execution outcome are pending this log entry. No APK build, signing, or artifact success is claimed at this point.
- Risks: recursive ownership restoration may take time on the large downloaded source tree; hosted runner must still pass the 45 GiB disk preflight. API key restrictions are configured by the repository owner and the key remains a Google credential; rotate it if it is ever exposed.


### Corrected ARM64 workflow run started

- GitHub Actions run `47498533988`, job `145607069992`, triggered by source commit `f02c60789df134fab4517ce7e133a4f67350c9ab`.
- Run URL: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47498533988
- Job setup and checkout succeeded. Runner disk reclamation is in progress; Fedora image build and the source/prebuild/compile/sign step have not started at the latest check.
- This confirms the corrected workflow was accepted and queued. It does not yet establish that disk preflight, source acquisition, prebuild, compilation, signing, or artifact upload will succeed.


## 2026-12-05 — Diagnose and correct container build-root resolution

### Failed run diagnosis
- Run `47498533988`, job `145607069992`, failed in the combined source/prebuild/build step before source acquisition. Runner disk reclamation and Fedora image creation succeeded.
- Logs show the inherited environment setup detected Linux/Ubuntu and attempted to create `/home/runner/work/Kitsune/Kitsune/build`, then failed creating the build directory and ADB link with permission denied.
- The workflow mounted the checkout at `/app` but did not explicitly set inherited `IRONFOX_ROOT`. The environment bootstrap can reuse an already-set root path, so it must be pinned to the container mount point rather than relying on path discovery across the bind mount. The prior EXIT ownership trap did not fix this earlier failure point.

### Corrective change
- Source commit `4e4f779fd949c11c409943eb03020cc2ec511d0d` — `fix: pin build root inside container workspace`.
- Added Docker environment setting `IRONFOX_ROOT=/app` to ensure all inherited scripts resolve build, source, and output directories under the mounted container workspace. This prevents accidental use of the runner-host absolute path from inside the container.
- Kept Safe Browsing key handling, temporary signing material, ownership restoration, source pin, prebuild, ARM64-only target, signing fingerprint check, and artifact-only behavior unchanged.

### Validation and next run
- Workflow file was read back after commit; runtime confirmation is pending.
- The commit should trigger a new `dev` push workflow. Inspect run `47498533988`'s replacement before claiming progress. No APK was produced by the failed run.


## 2026-12-05 — Trace repeated host-path permission failure

### Evidence from run 47499144995
- Run: `47499144995`; job: `145608970097`.
- The failure occurs immediately after container entry while environment setup detects Linux/Ubuntu and attempts to create `/home/runner/work/Kitsune/Kitsune/build`; it fails with permission denied before source acquisition.
- The previous correction passed `IRONFOX_ROOT=/app`, but this did not change the path used for the build directory. The error path specifically corresponds to `IRONFOX_BUILD`, whose default in `scripts/env_common.sh` is `${IRONFOX_ROOT}/build` unless already set.
- Inspected `scripts/env.sh`, `scripts/env_common.sh`, `scripts/get_sources.sh`, `scripts/prebuild.sh`, `scripts/build.sh`, `Containerfile`, and the full failing job log. No tracked `scripts/root.txt` or root-level `env_override.sh` exists on the inspected branch.

### Corrective source change
- Commit `3198fb5f3923c2b32d42cc115895ad97b734af8a` — `fix: pin Kitsune build directory inside container`.
- Updated `.github/workflows/kitsune-arm64-build.yml` to pass both `IRONFOX_ROOT=/app` and `IRONFOX_BUILD=/app/build` explicitly into the Fedora container. This directly pins the failing build directory rather than relying on the inherited default.
- Kept Safe Browsing key handling, temporary signing files, PKCS12 signing, certificate fingerprint verification, ARM64-only target, and workspace ownership restoration unchanged.

### Validation and status
- Static workflow edit applied with an expected-file-SHA check. A new push-triggered run is expected from this commit; inspect it before claiming the path issue is fixed.
- No APK was produced by run `47499144995`. No source acquisition or compilation was reached.


## 2026-12-05 — Correct container workspace path mapping

### Failed run and confirmed evidence
- Run `47499772804`, job `145610936416`, source commit `3198fb5f3923c2b32d42cc115895ad97b734af8a`, completed with failure before source acquisition.
- The runner mounted the checkout at `/app`, while the inherited environment bootstrap still attempted to create `/home/runner/work/Kitsune/Kitsune/build`. The job log shows `mkdir` and ADB-link setup failing on that host-absolute path. The explicit `IRONFOX_ROOT=/app` and `IRONFOX_BUILD=/app/build` values did not resolve the path mismatch.
- Inspected the workflow, `scripts/env.sh`, `scripts/env_common.sh`, `scripts/get_sources.sh`, `scripts/prebuild.sh`, and the planning README/rules. The error is in container path visibility/environment setup, not a Gecko compile or signing failure.

### Workflow correction
- Source commit `0893e5cb452a4947158c02ac943a20243085ff51` — `ci: mount workspace at its canonical path`.
- Changed the Docker bind mount and working directory to use the exact `$GITHUB_WORKSPACE` absolute path, and set `IRONFOX_ROOT` and `IRONFOX_BUILD` to that same path. This makes the runner path referenced by inherited scripts visible inside the container instead of mapping the checkout only to `/app`.
- Kept Safe Browsing API-key handling, temporary PKCS12 signing material, fingerprint verification, ARM64-only target, workspace ownership restoration, and artifact-only upload unchanged.

### Validation and status
- Workflow file update applied using the previously fetched blob SHA. GitHub Actions should enqueue a new push-triggered run for commit `0893e5cb452a4947158c02ac943a20243085ff51`; runtime confirmation is pending.
- Run `47499772804` produced no APK and no artifact. Source acquisition, prebuild, compilation, signing, and fingerprint verification were not reached.
- Risk: the corrected absolute-path mount must still be confirmed by the next run; do not assume it is fixed until environment setup completes and source acquisition begins.


## 2026-12-05 — Fix container workspace write permissions

### Failure evidence
- Run `47500166734`, job `145612164032`, source commit `0893e5cb452a4947158c02ac943a20243085ff51`, failed during environment bootstrap after the Fedora toolchain image built successfully.
- Log confirms `get_sources.sh` sources `scripts/env.sh` before source acquisition. Environment setup calls `add_to_path`, which attempts to create `$IRONFOX_BUILD/path`; this failed with permission denied. The same path was also used for the ADB symlink.
- The previous workflow prepared `build/set-hook` only inside the container, after `get_sources.sh` had already sourced the environment. It also ran the container with the default container user, which did not have reliable write access to the runner-owned bind mount under this runner's Docker user namespace.

### Correction
- Source commit `a545559eae81b0077dd05d1859318c074b54ccfc` — `ci: run container as workspace owner`.
- Before Docker starts, create runner-owned `build/home` and `build/set-hook` directories/files on the host. This ensures the environment bootstrap can immediately create `build/path` and skips contributor-only Git hook installation.
- Run the container with the runner's numeric UID/GID via Docker `--user`, and set `HOME` to the writable workspace-local `build/home` directory. Keep the canonical absolute-path bind mount and root/build variables.
- Signing secret handling, Safe Browsing key handling, ARM64-only build, fingerprint verification, and artifact-only upload remain unchanged.

### Validation and status
- Workflow commit applied; push-triggered run expected for `a545559eae81b0077dd05d1859318c074b54ccfc`. Runtime validation is pending.
- Run `47500166734` did not acquire sources or produce an APK. No compilation or signing was reached.
- Risk: verify the container UID/GID can write the workspace and that any tools invoked during source/prebuild stages do not require root. Do not claim success until the next run passes environment setup and subsequent stages.


## 2026-12-05 — Diagnose Safe Browsing key propagation and correct CI secret mounting

### Failed run evidence
- Run #10: `47500528561`, job `145613302448`, source commit `a545559eae81b0077dd05d1859318c074b54ccfc`.
- Runner disk cleanup, Fedora toolchain image build, source acquisition, and prebuild all completed. The build then failed in inherited environment validation because `IRONFOX_SB_GAPI_KEY_FILE` was not resolving to an existing file.
- The previous workflow created the secret files inside the container shell and exported their paths there. Although the key secret was present in the Actions step environment, the build's later environment initialization did not see a valid key-file path. No Gecko compilation, APK signing, or artifact upload was completed.
- Inspected the failed job log, `.github/workflows/kitsune-arm64-build.yml`, `scripts/env.sh`, `scripts/env_common.sh`, and `scripts/build-if.sh`. The failing validator requires the Safe Browsing path to exist when the Gecko build environment initializes.

### Correction on dev
- Commit `093690061045079eda61b96083e049e5ad7a8913` — `fix: mount CI secrets as explicit read-only files`.
- The Actions host step now creates the temporary signing directory under `/tmp`, writes the PKCS12 keystore, passwords, and Safe Browsing key there with restrictive permissions, and mounts that directory read-only into Docker.
- Docker now receives the exact `IRONFOX_SB_GAPI_KEY_FILE` path directly at container creation, alongside the signing file paths and alias. This removes reliance on a later shell export for the Safe Browsing key and keeps secret contents out of command arguments and Git.
- The host EXIT trap removes the temporary secret directory and restores workspace ownership. ARM64-only build, pinned source, Safe Browsing enforcement, certificate fingerprint verification, and artifact-only upload remain in place.

### Validation and current status
- Read back the committed workflow and confirmed the temporary secret directory is mounted read-only and the Safe Browsing file path is passed explicitly.
- Run #10 produced no APK or artifact. The new run must be monitored to verify environment validation, compilation, signing, fingerprint comparison, and artifact upload. No success is claimed yet.


## 2026-12-05 — Follow-up: Safe Browsing path still not present in final environment bootstrap

### Failed run evidence
- Run #11: `47501484996`, job `145616289307`, source commit `093690061045079eda61b96083e049e5ad7a8913`.
- Disk cleanup, toolchain image creation, source acquisition, and prebuild completed. The job failed at the post-build environment initialization because `IRONFOX_SB_GAPI_KEY_FILE` did not resolve to a readable file. No signed APK or artifact was produced.
- Confirmed the workflow's Docker invocation included the Safe Browsing path, and the Actions secret was present (masked) in the host step. The earlier change alone did not establish that the build shell retained a valid path through the inherited environment initialization.

### Correction on dev
- Commit `453e50c3c6604f1603c86db5e1f6cb9b3615db84` — `fix: explicitly export Safe Browsing key in build shell`.
- Docker now passes the temporary key-file path under a separate `KITSUNE_SAFE_BROWSING_KEY_FILE` name. The container's primary build shell explicitly exports that value as `IRONFOX_SB_GAPI_KEY_FILE` before source acquisition, prebuild, compilation, and the final environment reload.
- Added an early non-empty/readable-file check inside the container. This distinguishes an environment propagation problem from a bind-mount/permissions problem without printing key contents.
- Temporary secrets remain outside the checkout, mounted read-only, mode-restricted, and removed by the host EXIT trap. No secret values are logged.

### Validation and status
- Workflow change committed; automatic run triggered by push. Awaiting run ID and runtime result.
- This is a diagnostic hardening change; it is not yet proven to fix the underlying failure. No build/signing success is claimed.


## 2026-12-05 — Safe Browsing override hook and run #12 diagnosis

### Run #12 failure
- Run `47502348059`, job `145618966147`, source commit `453e50c3c6604f1603c86db5e1f6cb9b3615db84`, failed after source acquisition and prebuild. The mounted key file passed the early non-empty/readable preflight, but the inherited Gecko build validation later received an empty/default Safe Browsing path. No APK was compiled, signed, or uploaded.
- Inspected the complete failed job log plus `scripts/env.sh`, `scripts/env_common.sh`, `scripts/build.sh`, `scripts/build-if.sh`, and `scripts/utilities.sh`. The supported override mechanism is `env_override.sh`, sourced by `env_common.sh` before defaults are applied. The previous workflow's direct shell export was not retained as a valid value at the Gecko build validation point.

### Workflow correction on dev
- Intermediate commit `6e31985f5c1f755556817e663a07c4f477441d6c` added a temporary, mode-600 root `env_override.sh` in the container to set `IRONFOX_SB_GAPI_KEY_FILE` from the mounted path. Its heredoc form was immediately replaced before the next queued build.
- Commit `35cd27aadd0cfb4e8f3b992c34bfc37c4d0de33f` writes that temporary override with quoted `printf` arguments, avoiding heredoc indentation ambiguity. It refuses to overwrite an unexpected pre-existing override and removes the temporary file with an EXIT trap. The key itself remains in the read-only mounted temp directory outside Git.
- Run #13 (`47503487437`) was triggered by the intermediate commit; run #14 (`47503513030`) is queued for the corrected commit. Verify the run #14 checkout SHA and early build logs before assessing the fix.

### Validation and remaining risks
- Read back the workflow and confirmed the final script creates the override using `printf`, sets restrictive permissions, and removes it on exit.
- Run #12 produced no APK. Run #13 uses the intermediate workflow revision and is not the validation run for the final script. Run #14 must prove Safe Browsing validation, compilation, signing fingerprint, ARM64 APK presence, and artifact upload.


## 2026-12-05 — Safe Browsing override path fix

### Run #14 diagnosis
- Run `47503513030`, job `145623442448`, source commit `35cd27aadd0cfb4e8f3b992c34bfc37c4d0de33f`, failed before compilation. The container preflight found the mounted key file, but when the temporary `env_override.sh` was sourced by inherited environment initialization, it expanded `KITSUNE_SAFE_BROWSING_KEY_FILE` and found it unset in that shell context.
- This confirms the key mount itself is present; the defect was a dependency on an environment variable surviving across every sourced/subprocess bootstrap.

### Source correction on dev
- Commit `ce87fb01ab1fac578b61c6bca4beba9d501e8209` changes the temporary override to use Bash `printf %q` to write the already-validated, non-secret mounted file path as a shell-quoted literal: `export IRONFOX_SB_GAPI_KEY_FILE=...`.
- The secret contents remain in the mode-600 file under the host temporary directory, mounted read-only. Only its path is embedded in a temporary mode-600 file inside the container; that file is removed by the EXIT trap. No credentials or key contents are committed.
- Static read-back confirmed the workflow now writes the literal path rather than expanding `KITSUNE_SAFE_BROWSING_KEY_FILE` at source time.

### Validation status
- Commit push triggers a fresh ARM64 workflow run. Pending: prove the inherited Safe Browsing validation accepts the path, complete Gecko/Fenix compilation, verify APK signature and expected certificate fingerprint, and upload the ARM64 artifact. No successful build is claimed yet.


## 2026-12-05 — Safe Browsing workflow quoting failure and host-side correction

- Inspected failed run #15: `47508123757`, job `145636970284`, source commit `ce87fb01ab1fac578b61c6bca4beba9d501e8209`.
- The Actions job environment contained the masked `KITSUNE_SAFE_BROWSING_API_KEY` secret. The job failed before Docker started: the single-quoted inner container script contained a `printf '...'` command, which terminated the outer shell string and caused the host runner to expand unset `IRONFOX_ROOT`. This was a workflow quoting defect, not evidence of an invalid Google API key.
- Corrected `.github/workflows/kitsune-arm64-build.yml` by creating the temporary root-level `env_override.sh` on the Actions host before Docker starts. The host uses Bash `printf %q` to write only the mounted temporary key-file path (not the key contents); the file is mode 600 and the host EXIT cleanup removes it and the temporary secret directory. The container now reads the already-present override during the first `env_common.sh` initialization. The read-only secret mount and early readability check remain.
- Workflow commits: `5d8c13f638423f660224047f2b34c57145c9983e` (host-side override change), then `5600bd0cf95c50976840d963d2c9367d40de369b` (corrected the printf newline escape after static readback).
- Run #16 `47508651478` was triggered by the intermediate commit; run #17 `47508687095` uses the corrected final commit. Monitor #17 for first bootstrap, source acquisition, prebuild, compilation, signing verification, and artifact upload.
- No APK has been produced or verified by run #15. The new runs are pending/in progress at the time of this note; no build success is claimed.


## 2026-12-05 — Gecko mozconfig loader shell correction

### Run #16 and #17 diagnosis
- Run #16 `47508651478`, job `145638616709`, source commit `5d8c13f638423f660224047f2b34c57145c9983e`, failed during the first inherited environment bootstrap because the host-generated Safe Browsing override path ended in `txtn`. This was the intermediate workflow's doubled-backslash newline escape.
- Run #17 `47508687095`, job `145641072815`, source commit `5600bd0cf95c50976840d963d2c9367d40de369b`, passed Safe Browsing file validation, source acquisition, and prebuild, then failed while Gecko loaded `configs/mozconfigs/ironfox.mozconfig`: `mozconfig_loader: 4: set: Illegal option -o pipefail`.
- The Gecko mozconfig loader is a Bash script but has a `/bin/sh` shebang. Mozilla Bugzilla bug 1018588 documents this exact loader/shebang mismatch and the correction to `#!/bin/bash` (https://bugzilla.mozilla.org/show_bug.cgi?id=1018588). This is a shell invocation issue, not a missing API key and not a need to weaken Gecko build options.

### Source correction on dev
- Added `patches/gecko-mozconfig-loader-bash.patch`, a one-line upstream-source patch changing only `python/mozbuild/mozbuild/mozconfig_loader`'s interpreter from `/bin/sh` to `/bin/bash`.
- Registered the patch in `scripts/patches.yaml` under Build System. The existing `prepare_firefox` flow validates and applies registered Gecko patches, preserving the pinned Gecko source and keeping the change reproducible.
- Source commits: `a62a892449b360875bee9d100159e92223a73807` (patch), `4d9a2f0a177e1d16b1c2242a7856d8c061687e09` (registry). Current `dev` head at documentation time: `4d9a2f0a177e1d16b1c2242a7856d8c061687e09`.
- A fresh Actions run was triggered by the registry update. It must prove the patch dry-run and application succeed, then continue through Gecko configuration/compile, Fenix packaging, APK ABI/package checks, signing fingerprint verification, and artifact upload. No APK success is claimed.


## 2026-12-05 — Gecko mozconfig caller diagnosis and correction

### Runs #18 and #19
- Run #18 `47510774078` used intermediate source commit `a62a892449b360875bee9d100159e92223a73807`; run #19 `47510781045` used registered-patch commit `4d9a2f0a177e1d16b1c2242a7856d8c061687e09`. Both failed during Gecko configuration with `mozconfig_loader: 4: set: Illegal option -o pipefail`.
- Run #19 logs prove that `gecko-mozconfig-loader-bash.patch` was found and applied during `prepare_firefox`. The previous diagnosis was incomplete: changing the loader's shebang alone cannot help because Gecko's Python caller explicitly starts it using the command `sh mozconfig_loader`, which bypasses the shebang.
- The job logs also confirm Safe Browsing validation, source acquisition, prebuild, and the microG build completed. No Gecko APK, signed artifact, or upload was produced.

### Corrected source patch on dev
- Updated `patches/gecko-mozconfig-loader-bash.patch` in commit `ac17ac8c5b6fa00db0dc0ec60fbe5dca673d54ab`.
- The patch now changes the Gecko caller in `python/mozbuild/mozbuild/mozconfig.py` to select `bash` on non-Windows platforms while retaining `sh` for Windows/MSYS, and retains the loader's `#!/bin/bash` shebang for direct execution.
- The existing Build System registry entry remains in `scripts/patches.yaml`; the existing patch flow will apply the expanded patch to the pinned Gecko source.
- This is a focused build-tool invocation correction. It does not change Gecko engine behavior, weaken privacy/security settings, or alter source pins.

### Validation and next run
- Inspected `.github/workflows/kitsune-arm64-build.yml`, `scripts/patches.sh`, `scripts/prebuild-if.sh`, and the run #19 job log. Confirmed the patch application step and traced the explicit `sh` invocation to Gecko's Python caller.
- Static source update committed; the new push should trigger the next ARM64 Actions run. That run must prove the updated patch applies, mozconfig evaluation passes, GeckoView compiles, Fenix packages, and the APK passes ABI/package/signature-fingerprint checks before artifact upload.
- No APK build success is claimed yet.


## 2026-12-05 — Gecko patch context correction after run #20

- Run #20 `47512765852`, job `145651563510`, failed in the patch validation stage before compilation. The log showed the new Python-caller hunk failed at line 130; the loader shebang hunk was separately recognized.
- Retrieved the exact pinned Gecko file `python/mozbuild/mozbuild/mozconfig.py` from `mozilla-firefox/firefox` at revision `33d569888c777e03a147c8318550602589eca55d`. The pinned source uses `env = sanitize_shell_env(os.environ)`, not the `env = dict(os.environ)` context assumed in the earlier patch. The changed shell line itself is present and unchanged.
- Updated `patches/gecko-mozconfig-loader-bash.patch` to use a minimal one-line hunk for the shell selection, avoiding unrelated context. Commit: `19d030e807923b96328978938afe1e4117e1df5a`.
- The new push triggers another ARM64 build. Required proof: both patch hunks pass dry-run against the pinned source, mozconfig evaluation succeeds, then GeckoView/Fenix compile and APK package/signature checks complete. No APK produced by run #20.


## 2026-12-05 — Gecko vendor branding conflict

- Source branch baseline before correction: `dev` at `19d030e807923b96328978938afe1e4117e1df5a`.
- ARM64 Actions run `47513988457` (job `145655325132`) passed runner setup, toolchain image creation, source acquisition, prebuild, and Gecko mozconfig-loader execution. Gecko configure then failed with `ConflictingOptionError`: `MOZ_APP_VENDOR=Kitsune` conflicted with an inherited implied `MOZ_APP_VENDOR=IronFox OSS`.
- Traced the conflicting value to `scripts/prebuild-if.sh:881`, which directly rewrites the pinned Gecko `mobile/android/moz.configure` vendor implication to `IronFox OSS`. This contradicted both `configs/mozconfigs/branding/common.mozconfig` and `patches/gecko-overlay/ironfox/ironfox.configure`, which set Kitsune as the vendor.
- Corrected only that exact prebuild substitution to write `MOZ_APP_VENDOR", "Kitsune"` instead. Source commit: `50122eedf734a32594e6edb950f72ac12843782c`.
- No security/privacy options or inherited hardening were changed. No APK was produced by run `47513988457`.
- Validation performed: inspected the failed job's full log, read the exact prebuild substitution and both Kitsune vendor declarations, and confirmed the source branch head before editing. A new workflow run is expected from the source commit; verify it actually starts and then check configure, compile, package, ABI, signing fingerprint, and artifact stages. This source edit has not yet been runtime-validated.


## 2026-12-05 — microG Maven dependency resolution

- Source branch baseline: `dev` head `50122eedf734a32594e6edb950f72ac12843782c`.
- ARM64 Actions run `47515175781` / job `145658996680` passed source acquisition, prebuild, Gecko configuration, Phoenix preparation, and reached the inherited microG/GmsCore build.
- Failure occurred while Gradle configured GmsCore's root buildscript classpath. It reported numerous established Maven Central artifacts as unavailable from the local Maven cache, Maven Central, and Google's Android Maven repository (including Kotlin Gradle Plugin 1.9.22, Wire 6.4.6, Guava 33.3.1-jre, protobuf 3.25.5, Dagger 2.28.3, and others). No source compilation began and no APK was produced.
- Inspected the exact pinned GmsCore source commit `f686900c68aa84d1605b52304f6615f3593c6f50`; its buildscript declares `mavenCentral()` and `google()`. Inspected `patches/microg-localize-maven.patch`, which adds the local Maven repository but had no alternate Central endpoint.
- Added Google's documented Google Cloud Storage mirror of Maven Central ahead of `mavenCentral()` in both GmsCore buildscript and subproject repositories, retaining the original Maven Central and Google repositories as fallbacks. Reference: https://storage-download.googleapis.com/maven-central/index.html (mirror availability is not guaranteed; it is a third-party mirror, not an official Google product).
- Source commit: `881922407e9ee3efce02fc760d6c6bdb4b1e8b8b` — `fix: add Maven Central mirror for microG build`.
- Validation so far: inspected the full failing Gradle resolution output, exact pinned GmsCore buildscript repository declarations, and current localize-maven patch. Patch application and mirror resolution must be confirmed by the next Actions run. No dependency was removed, no feature was disabled, and no signing checks were reached.


## 2026-12-05 — Correct malformed microG Maven mirror patch

### Run #23 diagnosis
- ARM64 Actions run `47516214365`, job `145662228652`, source commit `881922407e9ee3efce02fc760d6c6bdb4b1e8b8b`, failed during prebuild patch validation at `patches/microg-localize-maven.patch`: `/usr/bin/patch: **** malformed patch at line 13`.
- The run had passed source acquisition, Gecko configuration, and Fenix preparation. It failed before microG Gradle dependency resolution; therefore the Maven mirror had not yet been tested. No APK was compiled, signed, or uploaded.
- Read the notebook README and RULES, inspected the failed job log, fetched the current patch, and fetched the exact pinned GmsCore `build.gradle` at `f686900c68aa84d1605b52304f6615f3593c6f50`.

### Correction on dev
- Updated `patches/microg-localize-maven.patch` in commit `05a053ae4f76b4bf07379941bb559a40b8a47efc`.
- Both hunks add two lines; corrected unified-diff counts from `+6,7` to `+6,8`, and adjusted the second hunk's new-side start from line 122 to 123 to account for the first insertion.
- Kept `mavenLocal()`, the Google Cloud Storage Maven Central mirror, `mavenCentral()`, and `google()` in their existing intended order. No dependency, feature, Gecko code, or security/privacy setting was removed or weakened.

### Validation and status
- Static context comparison: the first hunk matches the pinned GmsCore `buildscript.repositories` block; the second matches `subprojects.repositories`. Hunk counts now match the two inserted lines per hunk.
- Updated `KITSUNE/README.md`, `FILE_MAP.md`, `TESTING.md`, and this work log on `kitsune/plan`.
- A new dev push should trigger ARM64 run #24. That run must prove patch application, Maven mirror resolution, full compile/package, APK ABI/package checks, PKCS12 signing fingerprint, and artifact upload. No APK success is claimed.


## 2026-12-05 — CI runtime and ABI scope investigation

- Investigated failed run #24 (47517852993, source 05a053ae4f76b4bf07379941bb559a40b8a47efc). Runtime approximately 1h56m. GitHub job log download returned 404/BlobNotFound; step metadata disagreed with overall failure. Exact final error unavailable, so no failure-stage guess is recorded.
- Verified ABI path: workflow calls build.sh arm64; build-if maps to arm64-v8a/Rust arm64; Fenix Gradle ABI include list is rewritten to that single ABI and universal APK disabled; ARM64 mozconfig targets aarch64-linux-android and disables Android bundle. No ARMv7, x86_64, or multi-ABI bundle target is invoked.
- Source archives are stored under external/downloads/ and existing archives are retained. Caching that directory can avoid repeat downloads while extracted sources remain fresh.
- build.mozconfig explicitly disables ccache and Cargo incremental. Mozilla documents sccache as a cross-build compiler cache for C/C++ and Rust, with warm-cache gains but slower initial use; candidate requires pinned toolchain/cache validation.
- Gradle user-home dependency/wrapper caches are suitable for repeat-run caching. Current HOME maps to build/home.
- Builder image is rebuilt on every fresh runner; Containerfile performs Fedora package update/install. A versioned, digest-pinned GHCR builder image can remove that repeated setup.
- Next recommended work: implement safe source archive and Gradle caches, failure-log artifact upload and stage timing; then prebuilt builder image; then evaluate sccache. Avoid caching mutated Gecko source/object trees until correctness and cache-size behavior are proven.
- No source/workflow change or build rerun was made during this investigation. No APK or build success is claimed.


## 2026-12-05 — Conservative CI speed and diagnostics improvements

- Verified source branch head before changes: `dev` at `05a053ae4f76b4bf07379941bb559a40b8a47efc`.
- Re-read the project notebook and inspected the current ARM64 workflow, Containerfile, pinned source versions, source-acquisition flow, and Gradle user-home location.
- Confirmed `scripts/get_sources-if.sh` removes its temporary `IRONFOX_DOWNLOADS` staging directory after acquisition. Therefore, caching `external/downloads/` would not preserve useful downloads between runs; that proposed cache was rejected rather than changing upstream cleanup behavior.
- Updated `.github/workflows/kitsune-arm64-build.yml`:
  - Added an Actions cache for `build/home/.gradle`, keyed by runner OS, the ARM64 job identity, pinned `scripts/versions.sh`, and Gradle build/wrapper metadata. The workflow runs only on trusted `dev` pushes or manual dispatch. No credentials, signing material, Safe Browsing key, source tree, or build objects are cached.
  - Added UTC start/end timestamps and elapsed seconds for source acquisition, prebuild, and the `arm64` compile/sign stage.
  - Tee'd the container build output to `build/kitsune-build.log` and configured a failure-only diagnostic artifact with three-day retention.
  - Added a post-build APK native-library inspection that fails unless the packaged ABI set is exactly `arm64-v8a`.
- Source commits: `74c01c1f9e9a40567295485bf660f735661dc9eb` (cache, timings, log artifact, ABI assertion) and `bdf4c70d03ac746493106077493f0ee2c9529019` (corrected shell printf escaping and signer-field parsing).
- Push of `bdf4c70d03ac746493106077493f0ee2c9529019` triggered workflow run #26, ID `47529156191`, at 2026-12-05T14:12:00Z. It was pending at the time of this update.
- ABI scope remains unchanged: workflow invokes only `./scripts/build.sh arm64`; this maps to Android `arm64-v8a`, and the Fenix configuration disables universal APK generation. The new APK check enforces the same one-ABI rule on the produced file.
- Static review performed on the updated workflow text. No hosted-runner execution result was available yet; YAML/action execution, cache hit behavior, build, APK ABI inspection, signing fingerprint, and artifact upload remain pending. No APK success is claimed.
- Risks/next steps: observe run #26; if it fails, use the retained diagnostic artifact. GHCR builder-image caching and sccache remain deferred until the current workflow changes are validated. No Gecko, security hardening, release flags, signing configuration, or ABI selection was changed.


### Superseded-run protection

- Changed workflow concurrency to `cancel-in-progress: true` in source commit `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`. A newer push/manual run in the same ARM64 concurrency group now supersedes stale running/pending work rather than allowing expensive builds of older commits to continue.
- At the time of this note, runs #25 (`47529137320`, commit `74c01c1f9e9a40567295485bf660f735661dc9eb`) and #26 (`47529156191`, commit `bdf4c70d03ac746493106077493f0ee2c9529019`) were still reported in progress/pending by the API. The next run triggered by the concurrency-policy commit should supersede them; verify actual cancellation and the latest run state before claiming it.

- Follow-up observation: the concurrency-policy push successfully cancelled stale runs #25 (`47529137320`) and #26 (`47529156191`). Latest run #27 (`47529265324`, source `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`) is queued. This confirms superseded-run protection is active; build execution remains pending.


## 2026-12-05 — ARM64 workflow run #27 failure investigation

### Baseline and paths inspected
- Source branch: `dev`; head verified as `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`.
- Planning branch before documentation update: `50c68f4953bfbf8d94d24d188437ae2440694f5b`.
- Read `KITSUNE/README.md`, `KITSUNE/RULES.md`, `KITSUNE/WORK_LOG.md`, `KITSUNE/TESTING.md`, and the current `.github/workflows/kitsune-arm64-build.yml`.
- Inspected GitHub Actions run #27 `47529265324`, job `145702651809`, raw run/job records, job steps, artifact listing, and attempted log retrieval. Compared its job-step signature with run #24 `47517852993`.

### Findings
- Run #27 concluded `failure` at `2026-12-05T16:13:35Z`, roughly two hours after its start.
- Setup, checkout, disk reclamation, Gradle cache restore, and Fedora builder-image creation completed successfully.
- The single combined source/prebuild/compile/sign step has `status=in_progress` and no completion timestamp even though the job itself is completed with failure. Both diagnostic and APK upload steps remain pending.
- Run #27 has zero artifacts. Job-log retrieval returns HTTP 404 `BlobNotFound`.
- Run #24 has the same pattern: combined build step remains `in_progress`, later upload steps remain pending, and logs are unavailable.
- No newer `dev` commit or later workflow run superseded run #27. Current `dev` head remains `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`.
- This points to an abrupt interruption/loss of the job runner while the combined step was active, but the available records do not establish why. OOM, runner infrastructure loss, and other interruption causes remain unconfirmed. No specific compiler failure can be inferred.
- No APK, package ID, ABI, signing fingerprint, or checksum was available to verify.

### Actions taken
- No source/workflow code was changed and no unchanged two-hour build was blindly rerun.
- Updated `KITSUNE/README.md` current source head, `KITSUNE/TESTING.md` with the run evidence and next diagnostic plan, and this work log.
- No Gecko, release flags, Safe Browsing behavior, signing identity, or ABI configuration was changed.

### Next step
- Refactor the workflow so source acquisition, prebuild, and compile/sign appear as separate Actions steps, and add periodic host/container memory, swap, disk, and Docker resource telemetry. Keep the pinned source and exact `./scripts/build.sh arm64` invocation. Then run one instrumented attempt and inspect the resulting stage/resource evidence before changing compiler or runner settings.


## 2026-12-05 — ARM64 runner interruption investigation and resource diagnostics

- Source branch before changes: `dev` at `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`.
- Investigated run #27: `47529265324`, job `145702651809`, source commit `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`. The job ran from `2026-12-05T14:13:26Z` to `16:13:34Z` (about two hours) and concluded failure.
- GitHub's job metadata still marks the combined source/prebuild/compile/sign step as `in_progress`; subsequent diagnostic and APK upload steps remained pending. The job-log endpoint returned HTTP 404 / `BlobNotFound`, and the run artifact list contained no artifacts. Therefore the exact failing command and cause remain unknown. This is consistent with the runner or job being interrupted before normal step completion, but does not prove why it happened.
- Compared run #24 (`47517852993`): it shows the same pattern — job conclusion failure, main step left `in_progress`, later steps pending, and unavailable logs. No specific compiler, Gradle, signing, or source error can be attributed to either run.
- Read GitHub's current Actions limits documentation: standard hosted jobs have a six-hour execution ceiling; the workflow already requests six hours. Increasing the timeout is not a supported diagnosis for these two-hour interruptions.
- Inspected `.github/workflows/kitsune-arm64-build.yml`, `Containerfile`, `scripts/build.sh`, `scripts/build-if.sh`, and `configs/mozconfigs/build.mozconfig`. The build runs inside one long-lived Docker command. The host runner's memory use and Docker container OOM state were not being recorded.
- Workflow commit `c1d3dd1d25978553e8cd9f15f065e22e10a85071`: added a 14 GiB Docker memory ceiling (reserving approximately 2 GiB on the standard 16 GiB public Ubuntu runner), one-minute host/container resource telemetry, and container exit/OOM inspection. Failure diagnostics now include both `build/kitsune-build.log` and `build/kitsune-resource.log`.
- Follow-up workflow formatting correction: `c1bf51003ea52094c64ed42b016072fefbc4b3d4`.
- Run #28 (`47546840556`) was triggered by the intermediate workflow commit; run #29 (`47546861904`) was triggered by the corrected workflow commit and is the intended validation run. The newer run supersedes the intermediate one under the workflow's concurrency policy.
- Static inspection confirms the only build command remains `./scripts/build.sh arm64`; no ARMv7, x86_64, universal APK, or bundle target was added. Signing, Safe Browsing, release settings, Gecko hardening, and package IDs were not changed.
- No APK, successful compilation, signature verification, or successful artifact upload is claimed. Next: inspect run #29's stage status, resource log, build log, and any uploaded artifact. If it fails, use the new telemetry to distinguish container OOM from a runner/infrastructure interruption before changing build settings.


## 2026-12-05 — Research: split builds and reduce ARM64 CI time

### Notebook and source state
- Read `KITSUNE/README.md`, `KITSUNE/RULES.md`, `KITSUNE/ARCHITECTURE.md`, `KITSUNE/DECISIONS.md`, `KITSUNE/TESTING.md`, and `KITSUNE/ROADMAP.md`.
- Source branch was `dev` at `c1bf51003ea52094c64ed42b016072fefbc4b3d4`.
- Run #29 (`47546861904`), job `145757398935`, was still in progress at the last check. Checkout, disk cleanup, cache action, and Fedora image build had passed; the combined build step remained in progress.
- No source branch changes were made during this research to avoid cancelling the active run under `cancel-in-progress`.

### Upstream IronFox investigation
Inspected the public `ironfox-oss/IronFox` mirror at `main`: `.gitlab-ci.yml`, `Containerfile`, `scripts/ci-build.sh`, `scripts/build-if.sh`, source/prebuild scripts, artifact upload/download helpers, and `scripts/env_common.sh`.

- IronFox runs a lightweight lint job, builds/publishes its Fedora image only when Containerfile/CI changes, then reuses the image in build jobs.
- Its CI separates GeckoView and Fenix. GeckoView uses a parallel architecture matrix with a two-hour job timeout; Fenix has a three-hour timeout and consumes GeckoView AAR artifacts.
- This split is coupled to Fenix's multi-ABI bundle: the Fenix job targets `bundle` and downloads AARs for ARM64, ARM, and x86_64. It is not directly suitable for Kitsune's one-ABI APK.
- Kitsune's `scripts/build-if.sh` supports a `geckoview` project target, but external GeckoView AAR consumption is wired into the fat-AAR/bundle path. A normal `arm64` Fenix build includes GeckoView in its dependency graph. A safe one-ABI job split requires a new, tested build-script handoff. Setting `bundle` would violate the ARM64-only requirement.
- GitHub-hosted jobs use fresh VMs. Separate jobs do not share prepared sources/object files without explicit artifact/cache transfer. Do not transfer the full prepared Gecko source tree until size and time are measured.
- Upstream GitLab caches Cargo registry/index/git and Gradle dependency caches.

### Critical cache path mismatch
- Current workflow caches `build/home/.gradle`.
- Current `scripts/env_common.sh` defaults: `IRONFOX_GRADLE_HOME=build/.gradle`, `IRONFOX_GRADLE_CACHE=build/gradle/cache`, `IRONFOX_MAVEN_LOCAL=build/.m2/repository`, and `IRONFOX_CARGO_HOME=build/.cargo`.
- The build explicitly passes `-Dgradle.user.home=build/.gradle`; therefore the current cache path misses the configured Gradle user-home dependency cache.
- Fix after run #29 ends. Do not push a new source commit while the run is active because the workflow cancels superseded runs.

### Other optimization research
- Mozilla documents sccache via `ac_add_options --with-ccache=sccache`; warm-cache gains can be substantial, while the first build is slower. Current Kitsune `configs/mozconfigs/build.mozconfig` explicitly disables ccache. Any experiment must use a pinned version, preserve release optimization/hardening, keep Cargo incremental disabled, and measure C/C++ and Rust hits separately.
- sccache has a GitHub Actions cache backend. Default GitHub cache storage is 10 GB/repository with seven-day inactivity eviction; additional storage can incur charges. Never cache secrets.
- Current workflow rebuilds the Fedora image each run. Upstream's build-on-change pattern suggests a GHCR image pinned by immutable digest and refreshed intentionally for security updates.
- GitHub public-repository standard Ubuntu runners are documented as 4 vCPU / 16 GB RAM / 14 GB SSD and free/unlimited for public repositories. Larger runners provide 8 vCPU / 32 GB and 16 vCPU / 64 GB options but are billed even for public repositories and require an eligible plan.

### Actions and validation
- Updated `KITSUNE/ARCHITECTURE.md`, `KITSUNE/TESTING.md`, `KITSUNE/DECISIONS.md`, and `KITSUNE/ROADMAP.md` on `kitsune/plan`.
- No source workflow modifications, cache fix, sccache integration, builder-image migration, or multi-job split was applied during this research pass.
- No APK build success is claimed. Next: let run #29 finish, correct the Gradle/Cargo cache paths, pin the builder image, and then prototype sccache. Revisit a single-ABI GeckoView AAR handoff only as a separately validated source/build-script change.


## 2026-12-05 — Diagnose runner communication loss and restructure ARM64 workflow

### Source branch baseline
- Repository: `Cutie-Cookie/Kitsune`.
- Source branch: `dev`.
- Head before changes: `c1bf51003ea52094c64ed42b016072fefbc4b3d4`.
- Run #29: `47546861904`; job: `145757398935`; failed after approximately 2h.
- New source commits: `96d32b2c8846fc817bf9b784f296a3dba1030cd1` and `1002a244e3b77fd20a86e1dab30bf261260b2c38`.

### Evidence inspected
- GitHub job annotation: hosted runner lost communication with the server; GitHub lists runner termination, CPU/memory starvation, and blocked network as possible categories.
- Run #29 step metadata showed the long build step still in progress even though the job concluded failure. Failure diagnostics and APK upload did not execute; the job log download returned `BlobNotFound`.
- User-provided build-step log excerpt (999 lines) showed active Gecko native compilation/linking, successful optimized Rust completion, then abrupt `Terminated`. No compiler error, explicit OOM message, or Docker state was present.
- Static inspection of `scripts/env_common.sh` confirmed actual dependency paths: `IRONFOX_GRADLE_HOME=build/.gradle`, `IRONFOX_GRADLE_CACHE=build/gradle/cache`, and `IRONFOX_CARGO_HOME=build/.cargo`.
- Root cause remains unconfirmed. OOM/host starvation is plausible but not proven; runner/network/infrastructure interruption remains possible.

### Source change
Updated `.github/workflows/kitsune-arm64-build.yml`:
- Split source acquisition, prebuild, compile/sign, and APK verification into separate GitHub Actions steps while keeping a single persistent Fedora container and shared checkout. This avoids transferring Gecko source/object trees between fresh runners.
- Limited the container to 3 CPUs, 12 GiB RAM, and 14 GiB combined memory+swap to leave more resources for the hosted runner and Docker host.
- Corrected cache paths to `build/.gradle`, `build/gradle/cache`, `build/.cargo/registry`, and `build/.cargo/git`.
- Kept the release build on `./scripts/build.sh arm64`; APK verification still requires exactly `arm64-v8a` and the expected release signing-certificate fingerprint.
- Preserved secret handling: signing material and Safe Browsing key are mounted read-only from a temporary directory and cleaned up; no secrets are cached or committed.
- Added/retained build log and host/container diagnostic collection. A total runner VM loss can still prevent the later upload step from running.

### Validation and result
- Read back the committed workflow and reviewed step boundaries, container lifecycle, secret mounts, cache paths, CPU/memory limits, ABI check, and certificate check.
- No hosted run has been started by this session. No build, APK, signature verification, cache hit, or artifact upload is claimed.
- Workflow execution and YAML/action semantics remain to be validated by the next GitHub Actions run.

### Risks and next steps
- 12 GiB container memory may still be insufficient for peak Gecko linking; if so, Docker should report a container-level OOM while preserving host capacity, allowing evidence-based adjustment.
- CPU cap may increase wall-clock time; compare stage durations against the previous ~2h interruption.
- If runner communication loss recurs despite headroom, investigate GitHub-hosted runner/network infrastructure and consider a larger runner only after evaluating cost.
- Next: trigger one revised ARM64 run, inspect the failing stage and diagnostic artifact, then verify the signed APK's package ID, sole ABI, certificate fingerprint, and SHA-256. Do not publish.


## 2026-12-06 — Confirm and correct ARM64 Gecko linker OOM

### Baseline and evidence
- Source branch head before the fix: `1002a244e3b77fd20a86e1dab30bf261260b2c38`.
- Planning branch head before this update: `027d6685505633016f883d4bb4c04057256ad743`.
- Run #31: `47563727169`; job: `145810736765`; diagnostic artifact: `15956470739`.
- Downloaded and inspected both artifact files: `kitsune-build.log` and `kitsune-resource.log`.
- Confirmed the build auto-selected four parallel jobs based on 15.6 GiB host RAM, although the Docker container was limited to 12 GiB.
- Resource samples repeatedly show the container at 12 GiB / 12 GiB (100%) during the `libxul.so` link. Host telemetry showed about 2.8 GiB available RAM and 2.0 GiB swap in use near failure. Final Docker inspection explicitly reports `OOMKilled=true`, `MemoryLimit=12884901888`.
- The final `basic_ios::clear: iostream error` / clang++ link failure is treated as a consequence of the container OOM. The captured logs contain no LLVM crash backtrace. This replaces the earlier unconfirmed LLVM/LLD-crash hypothesis.

### Research
- Read Mozilla's current Firefox build documentation for mozconfig parallel compilation. It documents `mk_add_options MOZ_PARALLEL_BUILD=4` as the supported control for limiting parallel build jobs.
- Verified `configs/mozconfigs/ironfox.mozconfig` sources `configs/mozconfigs/build.mozconfig` for the Gecko native build stage. Therefore the correction belongs in the project-owned build mozconfig, not as an ad-hoc shell override.
- Confirmed standard public GitHub-hosted Ubuntu runners provide 4 vCPUs and 16 GB RAM; larger runners have higher memory but are a paid/plan-dependent alternative. We should first fix the host/container detection mismatch without requiring paid infrastructure.

### Source change
- Updated `configs/mozconfigs/build.mozconfig` to add `mk_add_options MOZ_PARALLEL_BUILD=2`.
- Source commit: `0837b87d302034d96bd0a9d7705ce4de7803fe8a`.
- This preserves full LTO, `-O3 -ftree-vectorize`, Rust optimization, security/STL hardening, stripping, pinned Gecko source, signing, and the strict `arm64-v8a` package target.
- No linker, optimization, hardening, ABI, package ID, or signing setting was weakened.

### Documentation and validation
- Updated README, architecture, decisions (D-017), file map, testing, roadmap, and this work log on `kitsune/plan`.
- Planning documentation records the confirmed cause and pending validation.
- Static review confirms the new setting is loaded by the Gecko build mozconfig. A hosted CI run is required to prove Mozilla selects two jobs and that the link completes.
- The source push triggers the existing ARM64 workflow. No build success, APK, package identity, ABI, signature, checksum, or device runtime result is claimed yet.

### Next
- Inspect the new run without waiting for another prompt.
- Confirm the log says two parallel jobs; inspect resource telemetry at `libxul.so`.
- If the build succeeds, verify APK package ID, exactly one native ABI (`arm64-v8a`), expected release certificate fingerprint, and SHA-256. Do not publish.
- If it fails, use the new logs and resource evidence before making another change.


## 2026-12-06 — ARM64 OOM fix validation trigger investigation

- Verified source branch `dev` head before this session's CI guard: `0837b87d302034d96bd0a9d7705ce4de7803fe8a`; the previous latest run was #31 (`47563727169`) on older source commit `1002a244e3b77fd20a86e1dab30bf261260b2c38`.
- Inspected the active workflow trigger configuration: pushes to `dev` trigger the ARM64 workflow except documentation-only paths; manual `workflow_dispatch` is also enabled.
- The connected GitHub toolset exposes workflow inspection and failed-job reruns, but does not expose the Actions workflow-dispatch endpoint. Added a useful preflight guard to `.github/workflows/kitsune-arm64-build.yml` that checks `configs/mozconfigs/build.mozconfig` contains exactly `mk_add_options MOZ_PARALLEL_BUILD=2` before any expensive build setup.
- Source commit: `192bf23a8ec56e0c4ad3d54ba66906664206246e` (`ci: validate Gecko parallelism before ARM64 build`). Verified `dev` points to this commit and read back the updated workflow.
- Queried GitHub Actions runs for the new commit and for runs created after the commit; no run is currently registered. Therefore the push did not produce an observable run in the available API. Possible event suppression by the integration's authentication mechanism is not proven; do not claim that the build started.
- No old run was rerun because it would build the pre-fix source commit. No APK/build/signature success is claimed. Next required action is a genuine manual dispatch for workflow `kitsune-arm64-build.yml` on branch `dev`, or an equivalent user-authenticated push event. The connected toolset currently lacks the dispatch operation.


## 2026-12-06 — Repair malformed ARM64 workflow

- Source branch: `dev`; head before repair: `192bf23a8ec56e0c4ad3d54ba66906664206246e`.
- Read `KITSUNE/README.md`, `KITSUNE/RULES.md`, and the existing work log before source changes.
- Inspected `.github/workflows/kitsune-arm64-build.yml` and found the preflight step was corrupted: its grep expression ran into the next step, and the end of that step had been inserted inside the Gradle cache configuration. The workflow also contained duplicated disk-cleanup/cache sections. This made the YAML structurally invalid and likely explains why a manual dispatch did not produce a run.
- Replaced the workflow with a clean ARM64-only definition. Preserved `workflow_dispatch`, push trigger on `dev`, Gecko parallelism preflight (`MOZ_PARALLEL_BUILD=2`), disk check, dependency cache, Fedora container limits (3 CPUs, 12 GiB RAM / 14 GiB RAM+swap), pinned source acquisition, prebuild, ARM64 build, ABI verification, signing fingerprint verification, failure diagnostics, artifact upload, and secret cleanup.
- Source commit: `f0c84a40fa1a9add9f8b928df27422c22c337e16` — `fix: repair malformed ARM64 build workflow`.
- Verified `dev` points to this commit and fetched the workflow back. Workflow run listing and commit-specific run lookup still show no new run.
- The GitHub integration has file-write capability but no workflow-dispatch operation. The API run list remains at #31; no build is claimed to have started. GitHub Actions dispatch is still blocked by the integration's missing capability.
- No YAML parser, hosted workflow validation, compilation, signing, APK, or device test has been run. The workflow has only been read back and statically inspected.


## 2026-12-06 — Diagnose run #32 linker OOM and raise container allowance

- Source branch head before change: `f0c84a40fa1a9add9f8b928df27422c22c337e16`.
- Read `KITSUNE/README.md`, `KITSUNE/RULES.md`, and current `WORK_LOG.md` before source modification.
- Inspected workflow run #32 (`47633127271`), job `146030018714`, and downloaded diagnostic artifact `15985000604`.
- Run #32 was the correct manual dispatch on branch `dev`, commit `f0c84a40fa1a9add9f8b928df27422c22c337e16`. Preflight, disk cleanup, cache restore, container image build, signing-input preparation, source acquisition, and prebuild all succeeded. Failure occurred during ARM64 compilation/linking at `toolkit/library/build/libxul.so`.
- Exact failure: linker command exit code 1 following `Failed to hack ../../../dist/bin/libxul.so: basic_ios::clear: iostream error`. Diagnostic artifact showed Docker `OOMKilled=true`, container memory limit 12 GiB, peak observed use 12 GiB / 100%; runner host had 15 GiB RAM and 3 GiB swap. This confirms memory exhaustion; the iostream error is downstream, not an independent confirmed cause.
- The existing `MOZ_PARALLEL_BUILD=2` preflight passed, so limiting parallel jobs alone did not keep the final link below 12 GiB.
- Changed only the workflow container memory allowance from `--memory=12g --memory-swap=14g` to `--memory=13g --memory-swap=16g`, retaining 3 CPUs, Gecko configuration, LTO, optimizations, hardening, ABI scope, and signing verification.
- Source commit: `e6d13c3655e3f1c01757fabb2248cbd0bc152046` — `ci: raise ARM64 linker memory allowance`.
- No new build was started by the connected integration; no workflow-dispatch operation is exposed. No build success, APK, signature, or device test is claimed. The 13 GiB / 16 GiB allowance is a measured-evidence-based next attempt, but host-level memory pressure remains a risk on a 15 GiB runner.


## 2026-12-06 — Diagnose run #34 OOM and remove forced non-PGO Android LTO

### Baseline and run evidence

- Source branch baseline: `dev` at `e6d13c3655e3f1c01757fabb2248cbd0bc152046`.
- Planning branch was read before the change, including `KITSUNE/README.md`, `RULES.md`, `DECISIONS.md`, `TESTING.md`, `ROADMAP.md`, `FILE_MAP.md`, and `WORK_LOG.md`.
- Inspected run #34 (`47645800912`), job `146070394423`, and downloaded diagnostic artifact `15990494386` (`kitsune-build.log`, `kitsune-resource.log`).
- Source acquisition and prebuild succeeded. The compile/sign step reached `toolkit/library/build/libxul.so` and failed at the final link; APK verification and signing were skipped.
- Diagnostics conclusively report `ContainerExitCode=0 OOMKilled=true MemoryLimit=13958643712`. Resource samples show the container pinned at 13 GiB / 100%, while the 3 GiB host swap was exhausted. The `basic_ios::clear` / clang++ exit-1 output is a downstream symptom of the OOM kill.
- Mozilla parallelism was already capped at two jobs and the workflow preflight passed. Increasing the container from 12 to 13 GiB did not resolve the single-link peak and left the host with insufficient headroom.

### Root cause refinement and research

- The effective configure output explicitly contained `--enable-lto=full`, `MOZ_LTO=full`, and compiler/linker flags with `-flto=full`.
- The configure arguments did not contain `--enable-profile-use` or `--enable-profile-generate`; `MOZ_PGO=1` alone did not supply a PGO profile to the build.
- Inspected the exact pinned Firefox 161.0.1 `build/moz.configure/lto-pgo.configure`. It returns without enabling LTO when no LTO option/environment value is supplied.
- Reviewed Mozilla Bug 1530057, “Disable Android LTO for non-PGO (opt) builds.” Mozilla's documented Android policy disabled LTO for non-PGO opt builds after a measured 70–90% build-time regression; shipping PGO builds use LTO with profile data.
- Conclusion: Kitsune's forced Full LTO was not appropriate for this non-profile-driven Android build and was the remaining avoidable source of the excessive link-time memory demand. This does not indicate a keystore, ABI, source-download, or signing failure.

### Source changes on `dev`

1. `365d1def6ecc5aca1f37d2d1f754eaf099efabee` — `build: disable full LTO for Android non-PGO builds`.
   - Removed only `-flto=full` from `IRONFOX_COMPILER_FLAGS_DEFAULT` in `scripts/env_common.sh`.
   - Kept `-DNDEBUG`, `-O3`, stack-clash protection, stack protector, zero-initialized automatic variables, and `-fwrapv`.
2. `bb9243d454b0d57823adefdf95956d4f19ca61e2` — `build: follow Mozilla Android non-PGO LTO policy`.
   - Removed explicit `--enable-lto='full'` and `export MOZ_LTO='full'` from `configs/mozconfigs/build.mozconfig`.
   - Kept `--enable-optimize='-O3 -ftree-vectorize'`, Rust optimization level 3, two-job parallelism, hardening, and stripping.
3. `1c0f4847f85e62f3cc498427d1405420906ae130` — `ci: restore runner headroom after disabling non-PGO LTO`.
   - Restored `.github/workflows/kitsune-arm64-build.yml` Docker limits to 3 CPUs, 12 GiB RAM, and 14 GiB combined memory+swap. This reserves more capacity for the hosted runner and avoids repeating the 13 GiB / host-swap exhaustion condition.

### Static validation and automatic run

- Read all three changed files back from `dev` and verified the final branch head is `1c0f4847f85e62f3cc498427d1405420906ae130`.
- Static assertions passed: no `-flto=full` remains in the compiler-flags default; no `--enable-lto` or `MOZ_LTO` override remains in `build.mozconfig`; `MOZ_PARALLEL_BUILD=2`, `-O3 -ftree-vectorize`, hardening flags, ARM64-only `./scripts/build.sh arm64`, and release signer fingerprint verification remain present.
- Push-triggered run #35 (`47659485217`) for the first source commit and run #36 (`47659488530`) for the second were automatically cancelled by the workflow concurrency group as later commits arrived. Run #37 (`47659493432`) started automatically for final source commit `1c0f4847f85e62f3cc498427d1405420906ae130`; at the last check it was `in_progress`. No manual dispatch was requested or performed.
- No run #37 build, APK, signing, or artifact success is claimed yet. Continue monitoring this exact run. Confirm the effective configure/compiler flags do not contain LTO, the `libxul.so` link completes, then verify package ID `dev.kitsune.browser`, sole ABI `arm64-v8a`, the established certificate fingerprint, and APK SHA-256. Do not publish the artifact.

### Planning notebook updates

- `KITSUNE/README.md` current source reference updated in planning commit `e3fc92c684ad8b0d04028f0b9c0ac7ebeaed6a32`.
- `KITSUNE/DECISIONS.md` updated D-017 and added D-021 in planning commit `b20f5079f88984528a7a93be71a5b6fcef828d01`.
- `KITSUNE/FILE_MAP.md` records the three changed source paths in planning commit `2bfcf08616bbae2f1b298acb588156677ed45cc6`.
- `KITSUNE/TESTING.md` records run #34 evidence and the next validation gates in planning commit `52f95f73014c96f9c2e0f9d2e1e9289198500372`.
- `KITSUNE/ROADMAP.md` now prioritizes validation of automatic run #37 in planning commit `d901c273997e9a3dddb94d95d0f6f66e3355ba01`.

### Risks and next step

- Disabling LTO changes the optimization strategy from the inherited IronFox default; it aligns with Mozilla's Android non-PGO policy, but runtime/performance and final binary behavior still require build and device validation.
- If the no-LTO link still OOMs, inspect the new link resource profile before changing limits again. Do not re-enable LTO or weaken hardening as an unmeasured workaround.
