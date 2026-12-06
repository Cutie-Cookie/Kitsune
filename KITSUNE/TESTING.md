# Validation and build guide

## Validation approach

Do not treat source inspection as proof that a patch applies or that the browser compiles. Validate changes at the lowest useful level first, then perform a complete build when authorized.

Suggested checks after source edits:

1. Inspect the changed source and patch registration.
2. Run whitespace/conflict checks such as `git diff --check`.
3. Parse structured configuration where possible (YAML, shell syntax, JSON after templates have been substituted).
4. Verify every patch applies to the exact pinned external source revision.
5. Run the project lint scripts where their prerequisites are available.
6. Only then perform the authorized Android build.

## Build prerequisites

- Docker or Podman is recommended; `./scripts/run-container.sh` opens the configured build environment.
- Allow roughly 50 GB of free disk space for a build variant because source trees, toolchains, and caches are large.
- Do not place credentials or signing keys in the Git repository.

## Standard source/build sequence

```sh
./scripts/run-container.sh
./scripts/get_sources.sh
./scripts/prebuild.sh
./scripts/build.sh arm64
```

Choose `arm`, `arm64`, `x86_64`, or `bundle` as needed. The source preparation step changes the downloaded tree in place; use a fresh source tree if you need to rerun prebuild from the beginning.

## Lint

The repository includes `scripts/lint.sh` and related lint helpers. Review `CONTRIBUTING.md` for the supported environment and the exact lint requirements.

## Release validation

Before publishing, verify:

- release and nightly APK package IDs from the generated manifests match `IDENTITY.md`;
- package signing certificates are stable and protected;
- release/nightly variants have the intended application IDs and labels;
- no generated manifest references IronFox update hosting;
- the updater manifest and every asset URL exist and serve valid content;
- checksum/version-code metadata matches the produced artifacts;
- install, upgrade, coexistence with IronFox, uninstall, and rollback behavior is tested;
- privacy/security functionality has not regressed.

## Build policy

Never run a full APK build unless explicitly requested. If a build is requested, record the exact command, variant, source commit, environment, result, and relevant output in `WORK_LOG.md`.
## Checks already performed

- **Fenix package patch content:** seven new hunks were checked against the exact pinned upstream `mobile/android/fenix/app/build.gradle` from Gecko commit `33d569888c777e03a147c8318550602589eca55d`. All seven old-side snippets matched; the transformed content produced the expected release/nightly IDs and removed the old release `.firefox` suffix.
- **Update templates:** both templates were parsed after substituting representative values for build placeholders. The release key was `dev.kitsune.browser`; the nightly key was `dev.kitsune.browser.nightly`.
- **Patch registration:** the Fenix branding patch is present in `scripts/patches.yaml` under its Kitsune name.

These checks are static only. They do not replace applying the full patch stack to a fresh source tree or building/running the browser.

## 2026-12-05 — Static icon/resource validation

- Inspected the supplied root app.png and notification.png from dev before processing. Both were 1254×1254 PNG files. app.png was opaque RGB; its artwork was separated into an alpha foreground while the adaptive background was set independently to exact #010101. The extracted visible-art bounds were 1149×829 px before scaling.
- Kept the adaptive foreground artwork inside a 64 dp square on the 108 dp canvas. This is inside Android's documented 66 dp safe zone; it was not cropped to a round/squircle mask.
- Generated five Android density variants (mdpi through xxxhdpi) each for the foreground and monochrome layer. Confirmed the five resource paths exist on dev and opened generated PNGs through image inspection.
- Verified the existing adaptive-icon XML points to @drawable/ic_launcher_foreground and @drawable/ic_launcher_monochrome. Updated the app-icon picker default foreground reference to the Kitsune resource.
- Inspected pinned Fenix source commit 33d569888c777e03a147c8318550602589eca55d and confirmed standard notification builders use R.drawable.ic_status_logo. The original notification art's visible alpha bounds were 1240×973 px; the resource set was trimmed to that content, normalized to white RGB while retaining its alpha, and centered on square 24 dp density canvases.
- Added legacy 48/72/96/144/192 px launcher and round-launcher fallbacks for debug, release, nightly, and beta; confirmed ten fallback resources exist in each channel source set.
- Read back scripts/prebuild-if.sh and confirmed it removes superseded source-set foreground vectors and legacy WebPs, replaces the source notification vector before overlay application, and normalizes the main/debug/nightly/beta adaptive background color to #010101.
- Verified root app.png and notification.png are removed after integration, five launcher foreground resources exist, five monochrome resources exist, and five status-logo resources exist in the main overlay.
- Corrected the notification PNGs to square density-sized canvases after the initial rectangular crop so Android receives a conventional square small-icon drawable.

These are repository/resource-level checks only. No prebuild, Gradle resource merge, Android build, emulator test, visual inspection on an installed app, or itel A666L device test was run. OEM launcher masks and Android 13 themed-icon rendering remain unverified.


### Additional private-shortcut coverage

- Inspected pinned Fenix PrivateShortcutCreateManager and confirmed it creates the private shortcut using R.mipmap.ic_launcher_private_round.
- Replaced the upstream main private-round adaptive resource with an overlay referencing the shared Kitsune foreground, monochrome resource, and launcher background color.
- Added five density-specific private-round fallback PNGs and updated the stable release private adaptive-icon XML resources to the same Kitsune layers.
- Updated prebuild cleanup for the two pinned upstream private foreground/background vectors and removed the superseded private art from the release overlay.

This was static resource-reference coverage; pinned-shortcut creation and icon display have not been tested on Android.


- Final source-set review found debug has its own adaptive-icon XML files and those upstream files did not declare a monochrome layer. Added debug overlay XML for both launcher and round launcher resources so the Android 13 themed-icon layer is included for debug too.


### 2026-12-05 — Adaptive icon API qualifier review

- Compared adaptive-icon resource locations with Android's official guidance: adaptive icon XML belongs in `mipmap-anydpi-v26`, because adaptive icons were introduced in API 26. Pre-26 resource selection should fall back to the density-specific launcher PNGs.
- Corrected the three Kitsune overlay XML paths on dev: debug `ic_launcher.xml`, debug `ic_launcher_round.xml`, and main `ic_launcher_private_round.xml` now live under `mipmap-anydpi-v26`, not unqualified `mipmap-anydpi`.
- The file contents were preserved byte-for-byte by reusing their existing Git blob. This is a path/qualifier correction, not a rendering change.
- Static tree readback and XML-path validation are required after the commit. No prebuild, resource merge, APK build, emulator, or physical-device test was run.


### 2026-12-05 — Private-browsing notification icon integration

- Checked the exact pinned Firefox source revision `33d569888c777e03a147c8318550602589eca55d`.
- Read `mobile/android/fenix/app/src/main/java/org/mozilla/fenix/session/PrivateNotificationService.kt`; its `buildNotification()` calls `setSmallIcon(iconsR.drawable.mozac_ic_private_mode_fill_24)`.
- Read the exact Android Components source drawable at `components/ui/icons/src/main/res/drawable/mozac_ic_private_mode_fill_24.xml`; this is the resource that must be replaced, not Fenix's regular `ic_status_logo`.
- Confirmed the source input is a 1254×1254, 8-bit RGBA PNG (color type 6), 593625 bytes.
- Moved the original asset into the A-C overlay as a `drawable-nodpi` bitmap and overlaid the same resource name with a layer-list constrained to 24dp.
- Confirmed the A-C overlay is applied by `prepare_ac()` after source preparation, so the replacement reaches the Android Components icons module without editing Fenix notification code.
- No prebuild, Gradle resource merge, APK/AAB build, emulator, or physical-device test was run. The bitmap is not alpha-trimmed/resampled; runtime sizing, tint, and contrast remain to be checked on Android 13.


## Android signing setup and validation

The inherited signing implementation is a post-build signing stage in `scripts/sign.sh`, using Android SDK `apksigner` for APKs and Bundletool for AAB/APKS output. It is not currently configured through a Fenix Gradle signing block.

The existing shell interface requires:
- `IRONFOX_ANDROID_KEYSTORE`: path to the PKCS12 keystore.
- `IRONFOX_ANDROID_KEYSTORE_PASS_FILE`: path to a one-line keystore-password file.
- `IRONFOX_ANDROID_KEYSTORE_KEY_ALIAS`: `kitsune-release`.
- `IRONFOX_ANDROID_KEYSTORE_KEY_PASS_FILE`: path to a one-line key-password file.

PKCS12 uses the same password for the keystore and private key. Separate password files may contain the same one-line value. Do not place either password file or the keystore in Git.

The user confirmed on 2026-12-05 that all four GitHub Actions repository secrets have been configured: `KITSUNE_ANDROID_KEYSTORE_BASE64` (Base64-encoded PKCS12 keystore), `KITSUNE_ANDROID_KEYSTORE_PASSWORD` (keystore password), `KITSUNE_ANDROID_KEY_ALIAS` (`kitsune-release`), and `KITSUNE_ANDROID_KEY_PASSWORD` (private-key password). Secret values must never be read into logs, printed, or committed. Important: the generated keystore is PKCS12 (`.p12`), not JKS.

The current repository contains `.gitlab-ci.yml` but no `.github/workflows/` workflow. The inherited `scripts/env_ci.sh` still points to IronFox-specific keystore paths and alias `ironfox`; the CI build script also gates Fenix builds to the upstream official repository. GitHub secrets do not automatically populate the file paths expected by the shell scripts. A first-party GitHub Actions workflow must decode the PKCS12 secret to a temporary `.p12`, create protected one-line password files, set the inherited `IRONFOX_ANDROID_*` variables to those temporary paths and `kitsune-release`, and clean up securely. `scripts/sign.sh` now passes `--ks-type='PKCS12'` to `apksigner` for APK signing (source commit `2f76e36eb7ab490a5f29cf94db10152f4c8b5977`). This change has only been read back; it has not been exercised against an APK. Bundletool has no corresponding documented `--ks-type` option in its `build-apks` command, so its PKCS12 handling must be verified with the pinned JDK/Bundletool combination before an AAB/APKS flow.

### Signing-key generation checks — 2026-12-05

- Generated a PKCS12 keystore outside the repository with alias `kitsune-release`, RSA-4096, SHA256withRSA, and 10,000-day certificate validity.
- Verified the keystore can be opened with its generated password and the alias resolves to a `PrivateKeyEntry`.
- Base64-encoded the keystore, decoded it again, and compared the decoded bytes with the original; exact round-trip passed.
- No APK/AAB was signed. No application build, source acquisition, prebuild, Gradle compilation, CI workflow, or device test was run.


### Architecture default — 2026-12-05

- Default Kitsune application build target is `arm64`, which maps in the inherited build script to Android ABI `arm64-v8a`.
- Do not use the `bundle` target for the user's normal device build: the inherited bundle target intentionally includes ARM64, ARMv7, and x86_64.
- Other ABI targets should only be built when explicitly requested.
- The current project notebook estimates approximately 50 GB free disk per build variant. The available execution container has only 30 GB total disk, no Docker/Podman executable, and cannot resolve GitHub for source acquisition; it cannot run this build.
- No GitHub Actions workflow or configured self-hosted runner is present in the repository. The secrets are configured but are not consumed yet. No build was attempted or claimed in this session.


## First-party GitHub Actions ARM64 workflow

Workflow path: `.github/workflows/kitsune-arm64-build.yml` on `dev`.

- Triggers: pushes to `dev` that change non-documentation source/workflow files, or manual `workflow_dispatch` on `dev`.
- Runner: `ubuntu-24.04`, with a six-hour job timeout. The workflow removes unused preinstalled toolchains, then requires at least 45 GiB free before building the Fedora 44 toolchain container. If the hosted runner cannot provide that space, it stops before downloading/building sources; a suitably provisioned larger/self-hosted runner will be needed.
- Target: release Fenix APK, `arm64` / `arm64-v8a` only (`IRONFOX_RELEASE=1`). No ARMv7, x86_64, AAB, or multi-ABI bundle is built.
- Signing: reads the four configured `KITSUNE_ANDROID_*` secrets, decodes the Base64 PKCS12 keystore inside the ephemeral container, creates mode-600 temporary password files, sets the inherited `IRONFOX_ANDROID_*` variables, and removes the temporary signing directory on exit. Secret values are never echoed or written to the workspace.
- Validation: after signing, `apksigner verify` checks the APK and the workflow compares the signer SHA-256 certificate fingerprint to the recorded Kitsune release certificate before renaming/copying the APK and uploading it as a seven-day Actions artifact.
- The workflow file was syntax-checked locally: YAML parsed and both host/container Bash scripts passed `bash -n`. This is not an execution/build test.
- Workflow commit: `141422c6327c48d273ec0b23e0fcfb678730cbba`.
- The GitHub connector can create/update repository files and inspect workflow runs, but it exposes no workflow-dispatch action. No run was visible for this commit when checked. Because API-created commits may not dispatch push workflows, manually start it from GitHub Actions if no run appears: select “Kitsune ARM64 Android build”, branch `dev`, then “Run workflow”.


### First ARM64 workflow run — 2026-12-05

- GitHub Actions run `47456694444` (run #1) started for workflow commit `141422c6327c48d273ec0b23e0fcfb678730cbba`.
- Live URL: `https://github.com/Cutie-Cookie/Kitsune/actions/runs/47456694444`.
- Latest status check: job setup, checkout, and runner disk reclamation succeeded; `Build Fedora toolchain image` is in progress. Source acquisition, prebuild, APK compilation/signing, and artifact upload have not started yet.
- This is an in-progress run, not a build result. Inspect the run again before reporting success/failure or distributing an APK.


## 2026-12-05 — First workflow failure and correction

- Run #1 `47456694444` failed in source acquisition after dependencies were downloaded. The failure was contributor Git-hook setup running because `IRONFOX_CI` was left at its default 0; exact error: `fatal: not in a git directory`.
- Corrected `.github/workflows/kitsune-arm64-build.yml` to export `IRONFOX_CI=1` before any inherited scripts source `env.sh`. The inherited hook setup is explicitly skipped in CI; no compile/signing checks were bypassed.
- Corrective source commit: `37e808f47ee46fcc78963b60c84cbef4f678f9fa`.
- Run #2: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47457811599 (job `145475598164`).
- Last checked: run #2 in progress at runner disk reclamation. No source acquisition/prebuild/compilation/signing result or APK artifact is yet available.


## 2026-12-05 — GitHub Actions CI-mode compatibility correction

- Run #2 (`47457811599`) failed with `ERROR: Missing CI type! Please set 'IRONFOX_CI_TYPE'.`
- Inspection showed `scripts/env.sh` only supports `IRONFOX_CI_TYPE=gitlab`; setting `IRONFOX_CI=1` is therefore not valid for this GitHub Actions workflow.
- Replaced that approach with the existing `build/set-hook` marker before source acquisition. The upstream hook-install call sites explicitly check this marker, so contributor-only hook setup is skipped without entering the GitLab-only CI initializer.
- Workflow correction commit: `ca349b5f045167c4da01f81a9c2ef132095f9203`.
- Run #3: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47458203646; job `145476903781`. Last checked: disk reclamation in progress.
- Build, signing, and artifact upload remain unverified.


### Third ARM64 workflow attempt — 2026-12-05

- Corrected workflow commit: `ca349b5f045167c4da01f81a9c2ef132095f9203`.
- Run #3: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47458203646 (job `145476903781`).
- Runner disk cleanup and Fedora toolchain image build both completed successfully.
- Source acquisition/prebuild/ARM64 compile/sign is currently active. No completion or APK artifact is confirmed yet.

## 2026-12-05 — Third ARM64 CI failure and correction

- Run #3 (`47458203646`, job `145476903781`) completed with failure after runner cleanup, container image creation, source acquisition, and prebuild all succeeded.
- The terminating error was the inherited `scripts/build-if.sh` allow-list rejecting the intentionally configured `IRONFOX_NAME=Kitsune`. The preceding Git dubious-ownership diagnostic did not terminate the step; execution continued until the explicit branding validation returned failure.
- Minimal correction on `dev`: commit `7dc8d5a8091083a0cd1961954cfd1a4f62cad35f` extends only the accepted display-name values to include `Kitsune` and `Kitsune Nightly`. Release channel and build target validation remain unchanged.
- A workflow comment commit `4e1fe2ffdf23013d40ba74f5e9f51cd9728c5f4f` triggered a fresh run against the corrected `dev` head.
- Run #3 uploaded no artifact. No APK compilation/signing success is claimed. Continue with full logs and artifact validation on the new run; require package `dev.kitsune.browser`, only `arm64-v8a`, the expected certificate SHA-256, and a calculated APK SHA-256 before handoff.


### Safe Browsing and workspace-permission CI correction — 2026-12-05

- Repository secret required: `KITSUNE_SAFE_BROWSING_API_KEY`. The workflow passes it through the Actions job environment into the Fedora container without echoing it, writes it to a mode-600 temporary file under `/tmp/kitsune-signing.*`, and exports `IRONFOX_SB_GAPI_KEY_FILE` to the inherited build scripts. The temporary directory is removed by an EXIT trap. Safe Browsing remains enabled; missing key is a hard failure.
- The container currently runs as root and bind-mounts the GitHub workspace. A host-shell EXIT trap now runs `sudo chown -R "$(id -u):$(id -g)" "$GITHUB_WORKSPACE"` after Docker exits so workspace files remain accessible to later host steps, even when the build fails.
- Workflow correction commit: `f02c60789df134fab4517ce7e133a4f67350c9ab`.
- Static read-back confirms the wiring and cleanup/ownership trap. Runtime validation is pending. Do not treat this as proof that Google accepted the key, that the build passed, or that signing succeeded.


### Corrected ARM64 run — 2026-12-05

- Run `47498533988`, job `145607069992`, source commit `f02c60789df134fab4517ce7e133a4f67350c9ab`.
- GitHub Actions accepted and started the corrected workflow; setup and checkout succeeded. Runner disk reclamation is currently in progress.
- Build stages, signing verification, and artifact upload remain pending. No APK is available yet.


### Container root-path correction — 2026-12-05

- Run `47498533988` failed before source acquisition: environment setup attempted to create build paths under the runner-host absolute checkout path, rather than the Docker bind mount at `/app`.
- Corrected workflow commit `4e4f779fd949c11c409943eb03020cc2ec511d0d` explicitly passes `IRONFOX_ROOT=/app` into the container. This forces the inherited environment to resolve paths inside the container mount.
- Runtime validation is pending the new workflow run. The previous attempt produced no APK.


### Explicit build-directory pin — 2026-12-05

- Run `47499144995` / job `145608970097` failed before source acquisition because environment setup tried to create `/home/runner/work/Kitsune/Kitsune/build`.
- Workflow commit `3198fb5f3923c2b32d42cc115895ad97b734af8a` now passes `IRONFOX_BUILD=/app/build` as well as `IRONFOX_ROOT=/app` to Docker. This addresses the exact directory variable named by the error.
- Runtime validation pending. Do not mark successful until the next run passes environment setup and reaches source acquisition.


### Canonical-path Docker mount correction — 2026-12-05

- Run `47499772804` failed before source acquisition because the container could not access the runner-absolute checkout path used by the inherited environment bootstrap. Mapping the checkout only to `/app` was insufficient; explicitly passing root/build variables also did not correct the observed path.
- Workflow commit `0893e5cb452a4947158c02ac943a20243085ff51` mounts the workspace at `$GITHUB_WORKSPACE` inside the container and uses that same path for the working directory, `IRONFOX_ROOT`, and `IRONFOX_BUILD`.
- Runtime validation is pending. Confirm the next run passes environment setup before treating this correction as effective. No APK was produced by run `47499772804`.


### Workspace ownership correction — 2026-12-05

- Run `47500166734` failed before source acquisition: environment setup could not create `build/path` or the ADB symlink under the mounted workspace.
- The root cause was execution/initialization order and container write permissions: `get_sources.sh` initializes `env.sh` before the in-container hook marker was created, and the default container user could not reliably write the runner-owned bind mount.
- Workflow commit `a545559eae81b0077dd05d1859318c074b54ccfc` now pre-creates runner-owned `build/home` and `build/set-hook` before Docker, runs Docker with the runner UID/GID, and points HOME to the writable build-local directory.
- Validation pending in the new GitHub Actions run. No APK was produced by run `47500166734`.


## 2026-12-05 — Safe Browsing key propagation follow-up
- Run #10 (`47500528561`) passed source acquisition and prebuild, then failed before Gecko compilation because `IRONFOX_SB_GAPI_KEY_FILE` did not resolve to a valid file during build environment validation.
- Workflow commit `093690061045079eda61b96083e049e5ad7a8913` moves temporary secret-file creation to the Actions host, mounts the directory read-only, and passes the exact key-file path directly to Docker as `IRONFOX_SB_GAPI_KEY_FILE`.
- Runtime validation remains pending. Confirm the next run passes Safe Browsing file validation and later verify the APK package, ABI, signature fingerprint, and artifact checksum. No APK from run #10 is available.


## 2026-12-05 — Safe Browsing path propagation: second follow-up
- Run #11 (`47501484996`) still failed after prebuild because the post-build environment reload could not validate `IRONFOX_SB_GAPI_KEY_FILE`. Source acquisition and prebuild completed; no APK was generated.
- Workflow commit `453e50c3c6604f1603c86db5e1f6cb9b3615db84` passes the mounted key path as `KITSUNE_SAFE_BROWSING_KEY_FILE`, explicitly exports it to `IRONFOX_SB_GAPI_KEY_FILE` in the main container shell, and checks the file is non-empty/readable before running build scripts.
- Next run must prove the path is visible at the early preflight and remains valid through the final `env.sh` reload. Then verify compilation, APK signature fingerprint, ABI, package ID, and uploaded artifact.


### Safe Browsing environment override — 2026-12-05

- Run #12 (`47502348059`) passed the container's mounted-key preflight and source/prebuild stages, but Gecko build validation later saw an unset/default `IRONFOX_SB_GAPI_KEY_FILE`. No APK was produced.
- The inherited `scripts/env_common.sh` explicitly supports a root-level `env_override.sh`, sourced before its defaults. Workflow commit `35cd27aadd0cfb4e8f3b992c34bfc37c4d0de33f` now creates a temporary override inside the container that exports the mounted key-file path, sets mode 600, refuses to overwrite an existing file, and removes it on shell exit. No key contents enter the checkout.
- Run #13 (`47503487437`) was triggered by an intermediate workflow commit and is not valid final-script verification. Run #14 (`47503513030`) is queued against the corrected commit. Pending checks: key validation, Gecko compilation, APK ABI/package, signing certificate fingerprint, and artifact upload.


### Safe Browsing override path correction — 2026-12-05

- Run #14 (`47503513030`) validated the mounted key file but failed when the temporary `env_override.sh` referenced `KITSUNE_SAFE_BROWSING_KEY_FILE` in a shell where it was unset. This was an override expansion issue, not a missing host secret or mount.
- Workflow commit `ce87fb01ab1fac578b61c6bca4beba9d501e8209` now writes the validated mount path as a shell-quoted literal using Bash `printf %q`. The key contents remain in the external read-only temporary mount. The in-container override is mode 600 and removed on exit.
- Pending fresh-run validation: Safe Browsing key acceptance, ARM64 compilation, APK signing fingerprint, and artifact upload.


## 2026-12-05 — Safe Browsing workflow host-side override correction

- Run #15 failed before Docker because nested single-quote parsing caused the host runner to expand unset `IRONFOX_ROOT`; the Actions log showed `KITSUNE_SAFE_BROWSING_API_KEY` was present (masked).
- The workflow now creates the temporary `env_override.sh` on the host before container startup. It contains only a shell-quoted path to the mounted key file, is mode 600, and is removed by the host EXIT cleanup. The secret value itself remains in the external mode-600 temporary file mounted read-only.
- Final workflow commit: `5600bd0cf95c50976840d963d2c9367d40de369b`.
- Run #17: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47508687095. Pending runtime validation. Run #16 used an intermediate workflow commit and is not the final-script verification.
- Required remaining checks: successful first environment bootstrap with Safe Browsing path validation, source acquisition, prebuild, ARM64 compilation, APK package/ABI verification, apksigner certificate fingerprint verification, and artifact upload.


## 2026-12-05 — Gecko mozconfig loader shell compatibility

- Run #16 failed during Safe Browsing override loading because the intermediate host `printf` wrote a literal `n` suffix. The final workflow commit `5600bd0cf95c50976840d963d2c9367d40de369b` corrected the newline escape.
- Run #17 passed the Safe Browsing file validation, source acquisition, and prebuild stages. Gecko configuration then failed with `/external/gecko/python/mozbuild/mozbuild/mozconfig_loader: 4: set: Illegal option -o pipefail`.
- Mozilla documents that `mozconfig_loader` is a Bash script incorrectly selected by `/bin/sh`; its interpreter must be `/bin/bash` (Bugzilla 1018588: https://bugzilla.mozilla.org/show_bug.cgi?id=1018588).
- Added and registered `patches/gecko-mozconfig-loader-bash.patch` in `scripts/patches.yaml`. The existing Gecko patch validation/application flow applies this one-line shebang correction to the pinned source.
- Commits: `a62a892449b360875bee9d100159e92223a73807`, `4d9a2f0a177e1d16b1c2242a7856d8c061687e09`. New run after registry commit is pending runtime validation. No APK produced by runs #16 or #17.
- Next required checks: patch validation/application, successful mozconfig evaluation, Gecko compile, Fenix APK packaging, exact package/ABI verification, `apksigner` certificate fingerprint, and artifact upload.


## 2026-12-05 — Gecko mozconfig caller correction

- Runs #18 (`47510774078`) and #19 (`47510781045`) both reached Gecko configuration and failed with `mozconfig_loader: 4: set: Illegal option -o pipefail`.
- Run #19's log confirms the registered shebang patch was applied. Further source inspection identified why it did not resolve the failure: `python/mozbuild/mozbuild/mozconfig.py` explicitly invokes the loader using `sh`, bypassing the shebang.
- Updated `patches/gecko-mozconfig-loader-bash.patch` in source commit `ac17ac8c5b6fa00db0dc0ec60fbe5dca673d54ab` to make the Python caller select Bash on non-Windows platforms and preserve the existing `sh` path for Windows/MSYS; the shebang correction remains.
- The new Actions run must confirm patch application and successful mozconfig evaluation before continuing to GeckoView compilation, Fenix packaging, ABI/package checks, signature verification, and artifact upload. No APK is available yet.


## 2026-12-05 — Gecko patch context correction

- Run #20 (`47512765852`) failed at Gecko patch dry-run. The log identified a context mismatch in the `mozconfig.py` hunk, not a failure of the shell-selection logic.
- Verified the pinned source directly at revision `33d569888c777e03a147c8318550602589eca55d`: `mozconfig.py` uses `env = sanitize_shell_env(os.environ)`, whereas the prior patch incorrectly expected `env = dict(os.environ)`.
- Updated the patch to use a minimal one-line hunk changing `shell = "sh"` to select Bash on non-Windows platforms, retaining the loader shebang hunk. Commit `19d030e807923b96328978938afe1e4117e1df5a`.
- Awaiting fresh run validation; no APK produced by run #20. Continue through mozconfig, Gecko compile, Fenix packaging, ABI/package, signature fingerprint, and artifact checks.

## Gecko vendor branding check

- The prebuild script rewrites the vendor implication in downloaded Gecko `mobile/android/moz.configure`. Keep this value synchronized with `MOZ_APP_VENDOR` in `configs/mozconfigs/branding/common.mozconfig` and `imply_option("MOZ_APP_VENDOR", "Kitsune")` in `patches/gecko-overlay/ironfox/ironfox.configure`.
- A mismatch causes Gecko configure to stop with `ConflictingOptionError` before compilation. The exact source-side substitution is in `scripts/prebuild-if.sh`; verify it emits `Kitsune` before launching a full build.
- Source commit `50122eedf734a32594e6edb950f72ac12843782c` contains the correction. Runtime validation is pending a fresh ARM64 workflow run.

## microG Maven dependency resolution

- GmsCore is pinned by `scripts/versions.sh`. Its buildscript and subprojects use Maven Central and Google's Android Maven repository, while `patches/microg-localize-maven.patch` adds the local Maven repository.
- If Gradle reports many known Maven Central artifacts missing during GmsCore classpath configuration, verify the exact URLs and repository responses before changing dependency versions or removing microG.
- The patch now places the Google-hosted Maven Central mirror (`https://maven-central.storage-download.googleapis.com/maven2/`) before `mavenCentral()` in both repository blocks, retaining Central and Google fallbacks. The mirror is a third-party mirror and may lag; confirm successful resolution in CI.
- Source commit `881922407e9ee3efce02fc760d6c6bdb4b1e8b8b`; patch application and actual dependency resolution remain pending CI validation.


## 2026-12-05 — microG Maven patch format validation

- ARM64 workflow run `47516214365` (job `145662228652`, source `881922407e9ee3efce02fc760d6c6bdb4b1e8b8b`) passed source acquisition, prebuild, Gecko configuration, and Fenix preparation, then failed while validating `patches/microg-localize-maven.patch`: `patch: malformed patch at line 13`.
- Inspected the exact pinned GmsCore `build.gradle` at `f686900c68aa84d1605b52304f6615f3593c6f50`. The patch's two hunks each add two lines, but their unified-diff headers declared only one added line; the second new-file start coordinate also failed to account for the first hunk's insertion.
- Corrected headers to `@@ -58,6 +58,8 @@` and `@@ -121,6 +123,8 @@` in source commit `05a053ae4f76b4bf07379941bb559a40b8a47efc`.
- Static comparison confirms the hunk context matches the pinned file's two repository blocks. The next fresh-source Actions run must still prove the patch dry-run/application and mirror dependency resolution; no compilation, APK, signing, or artifact was produced by run `47516214365`.


## 2026-12-05 — ARM64 target and CI runtime investigation

- Confirmed workflow calls only ./scripts/build.sh arm64; build-if maps this to arm64-v8a; Fenix Gradle ABI include list is narrowed to that single ABI and universal APK generation is disabled; ARM64 mozconfig targets aarch64-linux-android and disables Android bundle mode.
- Run #24 (47517852993) failed after about 1h56m. GitHub log-download endpoint returns 404/BlobNotFound and step metadata is inconsistent, so exact failure location is unknown.
- Identified repeat-run time sinks: no persistent Gradle home, source archives re-downloaded on fresh runners, Fedora toolchain image rebuilt on every run, and Gecko mozconfig explicitly disables ccache and Cargo incremental compilation.
- Recommended order: cache external/downloads and Gradle user home; build and digest-pin a GHCR toolchain image; evaluate Mozilla sccache with bounded trusted-branch cache; add per-stage timing and failure-log artifacts.
- No speed optimizations were applied; no changes to Gecko, security hardening, release flags, or ABI configuration.


## 2026-12-05 — CI diagnostics and cache validation plan

- The workflow now caches only `build/home/.gradle`, using a version/build-script-derived key and a trusted `dev` workflow trigger. Confirm the first run creates the cache and a later run restores it; a cache miss on the first run is expected.
- The source downloader deletes its temporary `IRONFOX_DOWNLOADS` directory at the end of source acquisition, so that directory is deliberately not cached.
- The workflow now emits per-stage UTC timestamps/durations and saves the container output to a failure-only artifact (`Kitsune-arm64-build-log`, three-day retention).
- After APK creation, the workflow inspects native library directory names and rejects the APK unless the only packaged ABI is exactly `arm64-v8a`. The build invocation remains `./scripts/build.sh arm64`; no other ABI or bundle is requested.
- Workflow commits: `74c01c1f9e9a40567295485bf660f735661dc9eb`, `bdf4c70d03ac746493106077493f0ee2c9529019`. Run #26 (`47529156191`) was pending at documentation time; no runtime validation is claimed.


- Concurrency now cancels superseded runs in the same ARM64 group. Verify that stale runs #25/#26 are cancelled and that the latest commit runs once; do not mistake a queued run for a build result.
- Latest workflow source commit: `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`.

- Observed concurrency behavior: runs #25 (`47529137320`) and #26 (`47529156191`) were cancelled after the newer commit; run #27 (`47529265324`) is queued. This verifies superseded-run cancellation, not build success.


## 2026-12-05 — ARM64 workflow run #27 interruption

- Workflow run: [#27](https://github.com/Cutie-Cookie/Kitsune/actions/runs/47529265324), job ID `145702651809`, source commit `546e5c8eda7db0cc3e0a1450d1935aa20d0197d5`.
- GitHub reports the run completed with conclusion `failure` at `2026-12-05T16:13:35Z`, approximately two hours after it started.
- The raw job record reports the combined `Acquire sources, prebuild, compile and sign ARM64 APK` step as still `in_progress` with no `completed_at`; all following diagnostic/APK artifact steps remain `pending`.
- The run has zero artifacts. Downloading job logs returns HTTP 404 `BlobNotFound`. The earlier long run #24 exhibits the same inconsistency: its combined build step remains `in_progress`, subsequent upload steps are `pending`, and logs are unavailable.
- This evidence is consistent with an abrupt runner/job interruption while the combined step was active. It does not identify the active sub-stage, prove an OOM, or establish a compiler/source error. Do not claim any particular root cause without additional evidence.
- No APK was produced; no signing or package/ABI verification ran to completion. The workflow's intended target remains exactly `arm64-v8a`.
- Next diagnostic change should make source acquisition, prebuild, and compile/sign separate GitHub Actions steps, retaining the same pinned source, release configuration, secret handling, and ARM64-only invocation. Add resource telemetry (memory, swap, disk, and container usage) during compilation so a runner interruption can be distinguished from a normal build-command failure where logs remain available.
- Do not simply rerun the unchanged combined step: runs #24 and #27 have the same missing-log/incomplete-step signature. Do not reduce release hardening or change ABI to work around this.


## 2026-12-05 — Hosted-runner interruption diagnostics

- Two ARM64 workflow attempts (#24 and #27) ended after approximately two hours while GitHub still reported the main combined build step as `in_progress`. Their later failure-diagnostic steps never ran, their job logs returned `BlobNotFound`, and no run artifacts were listed. The exact command and root cause are unknown.
- The workflow already requests the documented six-hour standard hosted-runner job limit; do not assume the two-hour cutoff is a configured workflow timeout.
- The latest workflow adds a 14 GiB Docker memory limit on the standard 16 GiB public Ubuntu runner, leaving headroom for the host. It records host memory/disk and Docker container usage once per minute and inspects Docker's `OOMKilled` state after exit.
- On the next failed run, inspect both `Kitsune-arm64-build-log` files: `kitsune-build.log` and `kitsune-resource.log`. A Docker OOM should now leave the host runner able to upload diagnostics. If both logs/artifacts are still absent and the step remains `in_progress`, investigate GitHub runner/infrastructure interruption rather than guessing at a compiler failure.
- Latest source workflow commits: `c1d3dd1d25978553e8cd9f15f065e22e10a85071` and formatting correction `c1bf51003ea52094c64ed42b016072fefbc4b3d4`. Latest validation run: #29, `47546861904`. No APK success is claimed.


## 2026-12-05 — CI stage, cache, and runner investigation

- Read the current IronFox GitHub mirror's `.gitlab-ci.yml`, `scripts/ci-build.sh`, `scripts/build-if.sh`, `scripts/get_sources-if.sh`, `scripts/prebuild-if.sh`, and artifact upload/download helpers. The upstream pipeline separates GeckoView and Fenix for a bundle build, and uses a parallel GeckoView architecture matrix. Its Fenix job downloads GeckoView AAR artifacts for all three ABIs. This pipeline shape must not be copied blindly into Kitsune's arm64-only APK workflow.
- Confirmed current Kitsune build script supports a `geckoview` project target, but the explicit GeckoView AAR handoff is tied to the fat-AAR/bundle path. A normal `arm64` Fenix build includes GeckoView in its dependency graph. No tested one-ABI external AAR handoff exists yet.
- GitHub-hosted jobs run on fresh VMs. Separate jobs therefore do not share a prepared source tree or build objects without explicit artifact/cache transfer. Do not transfer the full prepared Gecko tree until size, time, and correctness have been measured.
- **Cache bug found:** current `.github/workflows/kitsune-arm64-build.yml` caches `build/home/.gradle`, but `scripts/env_common.sh` sets `IRONFOX_GRADLE_HOME=build/.gradle` and passes that path explicitly as `-Dgradle.user.home`. The current Gradle cache path is therefore wrong for the actual Gradle dependency cache.
- Actual cache paths from `scripts/env_common.sh`: `build/.gradle`, `build/gradle/cache`, `build/.cargo`; Maven local is `build/.m2/repository`. Align the Actions cache with actual paths after the active run finishes. Upstream GitLab caches Cargo registry/index/git and Gradle cache directories. Validate cache hits and transfer time, not merely the cache action's success status.
- Mozilla documents sccache with `ac_add_options --with-ccache=sccache`; warm-cache gains can be substantial, but the first build is slower. Current Kitsune `configs/mozconfigs/build.mozconfig` explicitly disables ccache. Any sccache experiment must be pinned and validated without changing release optimization, security hardening, or the disabled Cargo incremental setting. Measure C/C++ and Rust hits separately.
- sccache supports a GitHub Actions cache backend. Default GitHub cache quota is 10 GB/repository and inactive entries are evicted after seven days. Keep the cache within the no-cost allowance unless the owner explicitly accepts paid storage. Do not store secrets in caches.
- Upstream IronFox builds its Fedora container image as a separate CI job only when Containerfile/CI changes. Kitsune currently rebuilds it on each run. A GHCR image pinned by digest, refreshed intentionally for security updates, is a high-value optimization.
- GitHub public-repository standard Ubuntu runners are documented as 4 vCPU/16 GB RAM/14 GB SSD and free/unlimited on public repositories. Larger runners are paid even for public repositories; 8-core/32-GB and 16-core/64-GB options exist but require eligible plans. Do not change runner size without checking account plan and cost.
- Active run #29 (`47546861904`) was in progress during this investigation; no source changes were made so it could continue.
- Static research only. No cache-path fix, builder-image migration, sccache integration, multi-job handoff, or successful build has been performed yet.


## Runner interruption recovery validation — 2026-12-05

- Run #29 annotation explicitly reports hosted runner communication loss. Its only available build-step log ends at `Terminated`; the job metadata leaves the long build step in progress and GitHub log download returned `BlobNotFound`. No explicit OOM or compiler error is present.
- Workflow commit `96d32b2c8846fc817bf9b784f296a3dba1030cd1` separates source acquisition, prebuild, ARM64 compilation/signing, and APK verification into independent steps using one persistent Fedora container/workspace.
- Follow-up workflow commit `1002a244e3b77fd20a86e1dab30bf261260b2c38` ensures the diagnostics directory exists even if an earlier step fails.
- Docker resource limits are 3 CPUs, 12 GiB memory, 14 GiB combined memory+swap, reserving additional capacity for the GitHub runner and Docker host. This is a mitigation to test, not a proven root-cause fix.
- Actions cache paths are aligned to `scripts/env_common.sh`: `build/.gradle`, `build/gradle/cache`, `build/.cargo/registry`, and `build/.cargo/git`.
- Workflow syntax has been reviewed from the committed file, but no hosted run has yet validated execution, cache hits, resource limits, APK output, signature, or artifact upload.
- Next authorized run must be checked for the exact stage that fails, runner annotation, Docker `OOMKilled`/exit code, host memory/disk snapshots, and whether diagnostics upload completes. Verify APK package ID, sole ABI `arm64-v8a`, certificate fingerprint, and SHA-256 before claiming success.


## Run #31 — confirmed container OOM at Gecko link (2026-12-05)

- Run: `47563727169`; job: `145810736765`; source commit: `1002a244e3b77fd20a86e1dab30bf261260b2c38`.
- Source acquisition and prebuild both completed successfully. The compile/sign step failed during `toolkit/library/build/libxul.so`; APK verification and upload were skipped.
- Downloaded diagnostic artifact `15956470739` and inspected both `kitsune-build.log` and `kitsune-resource.log`.
- Build log: `Parallelism determined by memory: using 4 jobs for 4 cores based on 15.6 GiB RAM and estimated job size of 1.0 GiB`.
- Docker telemetry: repeated samples at `12GiB / 12GiB` (100%); host had approximately 2.8 GiB available and 2.0 GiB of 3.0 GiB swap in use near failure. Final `docker inspect`: `OOMKilled=true`, `MemoryLimit=12884901888` (12 GiB).
- Final build output: `Failed to hack ../../../dist/bin/libxul.so: basic_ios::clear: iostream error`, followed by clang++ linker exit 1. This is consistent with the process being killed under the confirmed container memory limit; no LLVM crash/backtrace was found in the captured log.
- Corrective source commit: `0837b87d302034d96bd0a9d7705ce4de7803fe8a`, adding `mk_add_options MOZ_PARALLEL_BUILD=2` to `configs/mozconfigs/build.mozconfig`. This is Mozilla's documented way to cap build parallelism. It retains full LTO, `-O3`, hardening, pinned Gecko, and the sole `arm64-v8a` target.
- Next validation: confirm the next build reports 2 parallel jobs, observe peak container/host memory through the link, and then verify APK package ID, sole ABI, certificate fingerprint, and SHA-256 if compilation succeeds.
- No APK, signature, runtime, or build success is claimed by this diagnosis.

## 2026-12-06 — Run #34 OOM and Android non-PGO LTO correction

- Run #34: `47645800912`, job `146070394423`, source commit `e6d13c3655e3f1c01757fabb2248cbd0bc152046`. Source acquisition and prebuild succeeded; Gecko compilation reached the final `toolkit/library/build/libxul.so` link, then failed. APK verification/signing stages were skipped.
- Downloaded diagnostic artifact `15990494386`. Resource samples repeatedly showed `13GiB / 13GiB` (100%); host swap was fully consumed (3 GiB). Final Docker inspection reported `OOMKilled=true` and `MemoryLimit=13958643712`. The `basic_ios::clear` output is a consequence of the killed link process, not an independently established linker defect.
- Build log confirms `MOZ_PARALLEL_BUILD=2` was present, so parallelism was not sufficient to reduce the single final link's memory use. Configure arguments included `--enable-lto=full`, `MOZ_LTO=full`, and compiler/linker flags included `-flto=full`. No PGO profile-use or profile-generate argument was supplied.
- Mozilla Bug 1530057 records the Android non-PGO policy: disable LTO for non-PGO opt builds after a measured 70–90% build-time regression; shipping PGO builds use LTO. The pinned Firefox 161.0.1 `build/moz.configure/lto-pgo.configure` enables LTO only when explicitly requested.
- Corrective source commits on `dev`: `365d1def6ecc5aca1f37d2d1f754eaf099efabee` removes `-flto=full` from `scripts/env_common.sh`; `bb9243d454b0d57823adefdf95956d4f19ca61e2` removes forced Full LTO from `configs/mozconfigs/build.mozconfig`; `1c0f4847f85e62f3cc498427d1405420906ae130` restores workflow limits to 12 GiB RAM / 14 GiB combined memory+swap.
- Static readback checks passed: no `-flto=full` remains in the compiler default; no `--enable-lto` or `MOZ_LTO` setting remains in the build mozconfig; `MOZ_PARALLEL_BUILD=2`, `-O3 -ftree-vectorize`, hardening flags, ARM64-only build invocation, and signer fingerprint check remain present.
- Automatic push-triggered run #37 (`47659493432`) started for source commit `1c0f4847f85e62f3cc498427d1405420906ae130`. Runs #35 and #36 for intermediate commits were cancelled by the workflow concurrency policy. Run #37 is the validation attempt; no build, APK, signing, or artifact success is claimed yet.
- Required next checks: inspect run #37's effective configure flags for absence of LTO; confirm the `libxul.so` link completes; then verify APK package ID `dev.kitsune.browser`, sole ABI `arm64-v8a`, certificate fingerprint, and SHA-256. Do not publish the artifact.
