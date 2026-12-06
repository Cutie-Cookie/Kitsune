# Roadmap

Priorities are ordered by dependencies, not by visual appeal.

## P0 — Stabilize the new identity

- [ ] Verify the Kitsune Fenix package-ID patch applies cleanly to the pinned Gecko/Fenix revision.
- [ ] Verify release/nightly Gradle application IDs match `IRONFOX_APP_ID` and update-manifest keys.
- [ ] Check package namespace availability and make the final app-ID decision before any public release.
- [ ] Validate the custom shared-user ID behavior; decide whether to keep it or remove shared-user functionality.
- [ ] Audit the app label, about screen, settings strings, onboarding strings, and all supported locales for remaining user-visible IronFox branding.
- [x] Integrate the default Kitsune adaptive launcher foreground/background, monochrome layer, standard notification small icon, and legacy density fallbacks for debug/release/nightly/beta.
- [x] Integrate the Kitsune private-browsing notification glyph through the Android Components resource overlay (static integration only; runtime rendering remains unverified).
- [ ] Verify launcher masking, themed icons, and both standard/private notification glyph sizing on Android 13 devices, including the target itel A666L.
- [ ] Rebrand remaining alternative icon-picker choices, splash/onboarding artwork, about-screen artwork, and store assets.

## P0 — Separate infrastructure

- [ ] Inventory every inherited IronFox/Mozilla/third-party URL and service dependency.
- [ ] Decide whether Kitsune needs its own domain, issue tracker, documentation, and support destination.
- [ ] Design GitHub Actions automation without consuming IronFox's GitLab CI resources.
- [ ] Establish protected release signing outside the repository.
- [ ] Create first-party stable/nightly release workflows and produce artifacts with deterministic names.
- [ ] Generate and host valid update manifests and test the updater end to end before re-enabling it.

## P1 — Product and privacy review

- [ ] Review inherited Phoenix preferences and document their purpose, default, and privacy/security effect.
- [ ] Review remote asset lists, captive-portal checks, telemetry-related paths, and all third-party network endpoints.
- [ ] Decide on a privacy policy and support/documentation pages that accurately describe actual behavior.
- [ ] Review localization coverage for Kitsune onboarding and settings.
- [ ] Establish smoke tests for installation, first run, tabs, private browsing, extensions, downloads, permissions, and update behavior.

## P2 — Release quality

- [ ] Execute the full build matrix for supported Android architectures when authorized.
- [ ] Test clean install and side-by-side install with IronFox.
- [ ] Test upgrade from one Kitsune release to the next after the signing and package identity are finalized.
- [ ] Publish checksums, source revision, reproducible build information, and required notices with releases.
- [ ] Document release cadence and security update policy.

### Signing setup status — 2026-12-05

- A Kitsune PKCS12 release keystore has been generated outside Git and locally verified. It is not yet backed up by the owner or installed in any CI environment.
- The user confirmed all four GitHub Actions secrets have been configured. The keystore is PKCS12, not JKS.
- A first-party `.github/workflows/kitsune-arm64-build.yml` workflow now exists on `dev`; it bypasses the upstream GitLab-only CI wrapper and runs the normal source/prebuild/build scripts inside the existing Fedora container. It targets a signed release APK for ARM64 only and verifies the release certificate fingerprint.
- The workflow requires at least 45 GiB free on its Ubuntu hosted runner after cleanup. No run was visible immediately after the workflow file was committed; manual `workflow_dispatch` may be required.
- The APK signing command now explicitly selects PKCS12 in `scripts/sign.sh` (commit `2f76e36eb7ab490a5f29cf94db10152f4c8b5977`); it still needs a signed-artifact test.
- Next: start the new workflow from GitHub Actions if it was not auto-triggered, then resolve any runner/source/prebuild/build/signing failures and inspect the produced artifact. The workflow has not yet completed a build. Do not distribute signed builds until the certificate fingerprint and update-signing continuity are verified.


### ARM64 build target — 2026-12-05

- Default device APK target is `arm64` / `arm64-v8a` only. Other ABI targets and the multi-ABI `bundle` are out of scope unless separately requested.
- Build remains blocked on first-party Actions runner/workflow setup and sufficient disk: the documented build estimate is approximately 50 GB free per variant.


### Initial ARM64 workflow execution — 2026-12-05

- GitHub Actions run #1 (`47456694444`) has started. At the last check it was still reclaiming runner disk space; source acquisition and build steps were pending. This does not yet establish whether the hosted runner has sufficient disk or whether the APK can be built.


### ARM64 CI recovery — 2026-12-05

- First run #1 failed before prebuild because the container did not set inherited `IRONFOX_CI=1`; source acquisition incorrectly attempted a contributor Git pre-commit hook and stopped with `fatal: not in a git directory`.
- Fixed the workflow to set CI mode before invoking inherited scripts. Corrective commit: `37e808f47ee46fcc78963b60c84cbef4f678f9fa`.
- Run #2 is now active: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47457811599.
- Continue monitoring through source acquisition, prebuild, ARM64 compile, APK signature verification, and artifact upload. Do not mark the build complete until the APK and signing identity are verified.


### GitHub Actions compatibility follow-up — 2026-12-05

- Run #2 showed that inherited `IRONFOX_CI=1` invokes a GitLab-only initializer. Do not fake GitLab variables for GitHub Actions.
- Workflow now uses the inherited `build/set-hook` marker to skip only contributor Git-hook installation while preserving the normal non-CI source/build environment.
- Corrected run #3 is active: https://github.com/Cutie-Cookie/Kitsune/actions/runs/47458203646.


- Run #3 has passed runner disk reclamation and Fedora container image creation; the combined source acquisition, prebuild, ARM64 compilation, and signing step is active. No APK result yet.

### ARM64 build recovery — 2026-12-05

- Run #3 (`47458203646`) failed after source acquisition and prebuild because the inherited build validator only accepted upstream IronFox display names and rejected Kitsune's configured name. The earlier Git ownership diagnostic was non-terminal.
- Corrected `scripts/build-if.sh` on `dev` in commit `7dc8d5a8091083a0cd1961954cfd1a4f62cad35f`, allowing the two Kitsune channel names without changing release channel, package ID, ABI selection, or signing checks.
- Workflow trigger commit: `4e1fe2ffdf23013d40ba74f5e9f51cd9728c5f4f`.
- Next: monitor the new run, diagnose any further failure, then inspect the downloaded APK's package ID, sole ABI, release certificate fingerprint, and SHA-256. No APK has yet been produced; no release should be published.


### ARM64 GitHub Actions recovery — 2026-12-05

- [x] Add the Safe Browsing API-key repository secret to the workflow contract and provide it to the inherited build as a protected temporary key file (source commit `f02c60789df134fab4517ce7e133a4f67350c9ab`).
- [x] Restore runner workspace ownership after the root-running Docker build, including failure exits, to prevent host-side permission errors.
- [ ] Verify the new workflow run starts on `dev`, then complete source acquisition, prebuild, ARM64 compile, signing, fingerprint check, and artifact upload.
- [ ] Verify downloaded APK package ID, ABI, signing fingerprint, and SHA-256 before handoff.
- The latest previous run failed before source acquisition because Docker left workspace paths root-owned. The previous attempt also identified the missing Safe Browsing key path. The new correction addresses both; it has not yet been runtime-tested.


### ARM64 workflow root-path fix — 2026-12-05

- [x] Explicitly set `IRONFOX_ROOT=/app` in the Fedora build container so inherited scripts do not resolve workspace paths against the runner host.
- [ ] Confirm the replacement run passes environment setup and source acquisition, then completes prebuild, ARM64 compilation, signature verification, and artifact upload.
- Correction commit: `4e4f779fd949c11c409943eb03020cc2ec511d0d`. No APK from run `47498533988`.


### ARM64 environment path correction — 2026-12-05

- [x] Pin `IRONFOX_BUILD=/app/build` in the build container in addition to `IRONFOX_ROOT=/app`.
- [ ] Confirm the next run no longer targets the runner-host path and proceeds into source acquisition, prebuild, ARM64 compilation, signing verification, and artifact upload.
- Commit: `3198fb5f3923c2b32d42cc115895ad97b734af8a`.


## CI runtime optimization follow-up — 2026-12-05

- [x] Add a bounded Gradle user-home cache to the trusted ARM64 workflow.
- [x] Add stage timing and a short-retention failure log artifact.
- [x] Enforce exactly `arm64-v8a` in the produced APK.
- [ ] Verify cache save/restore and all new workflow checks in run #26 (`47529156191`).
- [ ] Build and digest-pin a versioned Fedora builder image in GHCR after the current workflow changes are validated.
- [ ] Evaluate Mozilla sccache without changing release optimization or hardening flags.
- Source archive caching is intentionally not planned: the current downloader removes its temporary archive staging directory after source acquisition.


- [x] Cancel superseded ARM64 workflow runs automatically through the concurrency group (`cancel-in-progress: true`).
- [ ] Verify the latest commit supersedes runs #25 and #26 and complete a single current ARM64 run.

- [x] Confirm superseded runs #25 and #26 were cancelled; latest run #27 (`47529265324`) is queued for the current workflow revision.


### ARM64 CI performance research — 2026-12-05

- [x] Inspect upstream IronFox GitLab pipeline and source-build stages.
- [x] Compare upstream GeckoView/Fenix job split with Kitsune's ARM64-only build dependency graph.
- [x] Identify actual Gradle/Cargo cache paths from `scripts/env_common.sh`.
- [ ] Fix the GitHub Actions Gradle cache path: replace unused `build/home/.gradle` with the actual `build/.gradle`; add bounded `build/gradle/cache` and selected `build/.cargo` registry/git caches. Wait until the active run ends before changing `dev`.
- [ ] Replace per-run Fedora image rebuild with a GHCR builder image pinned by immutable digest; refresh it intentionally for security updates.
- [ ] Prototype pinned Mozilla sccache integration and measure cold/warm build duration and hit rates without changing release optimization/security settings.
- [ ] Consider a one-ABI GeckoView AAR handoff only after designing and testing the build-script interface; never use the multi-ABI `bundle` target for the ARM64-only device APK.
- [ ] Continue investigating why previous GitHub-hosted runs stopped after about two hours. Current telemetry run #29 must complete before drawing a resource/OOM conclusion.


### Hosted runner interruption response — 2026-12-05

- [x] Split source acquisition, prebuild, compile/sign, and APK verification into separately visible workflow steps on one persistent runner/container.
- [x] Reserve host resources with Docker limits of 3 CPUs, 12 GiB RAM, and 14 GiB combined memory+swap.
- [x] Correct Actions cache paths to actual Gradle and Cargo dependency locations from `scripts/env_common.sh`.
- [ ] Validate the revised workflow in a hosted run; determine whether resource headroom prevents runner communication loss and inspect the resulting container diagnostics.
- [ ] Only after a stable baseline, pursue immutable GHCR builder-image reuse and a measured sccache trial.


## CI reliability follow-up — 2026-12-06

1. [x] Confirm Gecko parallelism is capped at two jobs; run #34 showed the setting was active, but the Full LTO link still exhausted memory.
2. [x] Diagnose run #34's 13 GiB container OOM and identify forced Full LTO as the remaining avoidable memory-heavy configuration.
3. [x] Remove Full LTO from the non-PGO Android build and restore the 12 GiB / 14 GiB container budget to protect host headroom.
4. [ ] Validate the automatic run #37: no LTO flags in effective configuration, complete `libxul.so` link, finish APK signing, and verify package ID, sole ABI, certificate fingerprint, and SHA-256. Do not publish it.
5. [ ] Only after a stable build, continue with the pinned Fedora builder image and safe compiler-cache evaluation.