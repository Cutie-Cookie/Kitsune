# Technical decisions

## D-001 — Preserve Gecko/GeckoView

**Decision:** Keep the existing Gecko engine and Fenix/GeckoView Android integration.

**Reason:** Kitsune is a browser fork and product rebrand, not an engine rewrite. The upstream engine, hardening, and build system are the foundation.

## D-002 — Separate Kitsune app IDs

**Decision:** Use `dev.kitsune.browser` for release and `dev.kitsune.browser.nightly` for nightly.

**Reason:** The app needs its own installation/update identity and must not impersonate or overwrite IronFox.

**Impact:** Kitsune installs alongside IronFox. Existing user data is not shared or migrated automatically. Treat these IDs as permanent once public builds are distributed.

**Caveat:** Confirm namespace availability before publishing.

## D-003 — Change the actual Fenix Gradle package ID

**Decision:** Modify Fenix's downloaded `mobile/android/fenix/app/build.gradle` through the registered Fenix branding patch: base ID `dev.kitsune.browser`, release with no channel suffix, nightly suffix `.nightly`, debug suffix `.debug`, and beta suffix `.beta`.

**Reason:** Setting a constant in Gecko configuration alone is not enough to change Android's actual package ID. The source Gradle application ID and channel suffixes must match the IDs in configuration and update manifests.

## D-004 — Use a Kitsune-only shared-user namespace

**Decision:** Change the Fenix beta/release shared-user value to `dev.kitsune.browser.sharedID` rather than retaining Mozilla's `org.mozilla.firefox.sharedID`.

**Reason:** The fork must not claim Firefox's shared-user identity. The existing manifest placeholders are retained for compatibility with the inherited source layout.

**Caution:** Android shared-user IDs are legacy/deprecated behavior. Verify the resulting manifests and installation behavior during validation; consider removing shared-user usage in a separate tested change if it is no longer required.

## D-005 — Disable the inherited in-app updater

**Decision:** Disable the built-in updater in both release and nightly mozconfigs.

**Reason:** Kitsune does not yet have a live update manifest, a signing process, or release automation. It must not fetch updates from IronFox or point to a non-existent Kitsune endpoint.

**Impact:** Update templates have been re-keyed and given a proposed GitHub Releases asset layout, but those URLs are not a functioning update service yet.

## D-006 — Use GitHub repository destinations initially

**Decision:** Replace application-facing IronFox support/repository/release defaults with the Kitsune GitHub repository, its README, and its Releases page.

**Reason:** The fork must stop advertising IronFox as its project home.

**Caveat:** A dedicated domain, support/issue tracker, documentation site, and release endpoint can be configured later. The repository URL is an interim destination.

## D-007 — Preserve internal upstream symbols and paths

**Decision:** Keep the `IRONFOX_*` configuration API, IFConstants names, core library namespace, preference prefixes, overlay directory names, and inherited patch filenames.

**Reason:** Those identifiers are source integration interfaces and are distinct from the user-facing product identity. Renaming them globally would create unnecessary compatibility and patch-maintenance risk.

## D-008 — Retain Firefox user-agent identity

**Decision:** Keep the Gecko user-agent application name as Firefox.

**Reason:** The user-agent is a web compatibility/fingerprinting surface, not the app's branding. Any change needs a separate review.

## D-009 — Keep Quad9 as the configured default DoH provider

**Decision:** Do not change the default `https://dns.quad9.net/dns-query` provider during the branding pass.

**Reason:** It is a third-party DNS provider endpoint, not an IronFox identity URL. Replacing it would be a separate product/privacy decision.

## D-010 — Defer inherited service endpoint migration

**Decision:** Leave the existing Phoenix references to IronFox-hosted service endpoints in place pending a focused audit.

**Reason:** These may provide real functionality (for example, captive-portal checks or uBlock Origin assets). Blindly replacing or deleting them could silently break behavior or introduce untrusted endpoints.

**Required before public release:** identify every service, its purpose, ownership, data sent, fallback behavior, and whether Kitsune can continue using it or needs a first-party alternative.
## D-011 — Update the computed display name in env_common

**Decision:** Change the two channel-specific `IRONFOX_NAME` values in `scripts/env_common.sh` to `Kitsune` and `Kitsune Nightly`.

**Reason:** The variable is declared `readonly` after `env_override.sh` is sourced and is consumed by prebuild substitutions. The existing override hook therefore cannot replace these computed values. Updating the two source assignments is the narrowest way to make those generated UI substitutions display Kitsune.

**Maintenance note:** The file's upstream comment discourages direct edits. This change is a documented exception because no functioning override is available for this specific computed value. Revisit it if upstream introduces a supported brand-name override hook.

## D-012 — Separate the adaptive launcher layers

Decision: Treat the supplied app.png as artwork for an Android adaptive launcher icon, not as a single square launcher bitmap. Use a transparent foreground resource and set the launcher background separately to exact #010101. Add a white monochrome layer for themed icons.

Reason: Android applies launcher masks to adaptive icons. Keeping the background out of the foreground prevents baked-in frames, permits the system mask to work correctly, and gives Android 13 launchers a dedicated monochrome layer when themed icons are enabled and supported. The foreground artwork is centered within a 64 dp square inside the 108 dp canvas, below the 66 dp safe-zone boundary.

Impact: Density-specific resources are supplied for mdpi, hdpi, xhdpi, xxhdpi, and xxxhdpi. The default and round launcher fallbacks are also supplied for all four app variants.

## D-013 — Replace the real Fenix small-notification icon resource

Decision: Replace Fenix's ic_status_logo vector resource with a trimmed white alpha-mask PNG derived from notification.png, keeping the same Android resource name used by Fenix notification builders.

Reason: The regular Fenix notification code references R.drawable.ic_status_logo; the old ic_ironfox_status_logo.xml was not that resource. Using the actual resource name updates regular Fenix small notifications without changing notification-builder code.

Impact: Use square 24 dp source canvases with density-qualified PNG variants. Preserve the source glyph's alpha silhouette, normalize its RGB to white, and center the content on the square canvas so transparent padding—not an oversized source image—controls the glyph bounds. Private-browsing notifications use a separate Android Components icon and are intentionally unchanged.


## D-014 — Rebrand the private-tab launcher shortcut too

Decision: Replace the separate Fenix private-tab shortcut artwork with the same Kitsune foreground, monochrome mask, and #010101 background used by the default app icon. Supply a legacy-density private-round fallback.

Reason: Fenix creates a pinned private shortcut from R.mipmap.ic_launcher_private_round. Leaving its separate upstream private foreground/background untouched would leave a non-Kitsune icon visible after integrating the main launcher art.

Impact: The private shortcut adaptive icon is overlaid under main, the release private adaptive resources use the Kitsune layers, and the upstream private vector resources are removed before overlay application.


## D-015 — Use a Kitsune-specific private-browsing notification glyph

**Decision:** Replace Android Components' `mozac_ic_private_mode_fill_24` drawable through the existing A-C overlay with the supplied Kitsune privacy artwork, while keeping the resource name and all notification-service code unchanged.

**Reason:** The persistent private-browsing notification is separate from Fenix's ordinary `ic_status_logo` notifications. Replacing the resource actually referenced by the pinned `PrivateNotificationService` keeps the distinctive private-mode signal without changing notification lifecycle or actions.

**Implementation:** Preserve the uploaded RGBA PNG as a `drawable-nodpi` source asset and use a bitmap-backed layer-list at the original resource name, constrained to a 24dp square. The A-C overlay is applied by `prepare_ac()` after the pinned source is prepared.

**Limits:** The source bitmap is retained at its original 1254×1254 dimensions and is scaled by Android's drawable system; it is not alpha-trimmed or resampled into density-specific PNGs. Confirm visual scale, tinting, and alpha behavior on Android 13 before release. No APK build or device test was performed for this change.


## D-016 — Establish a permanent Kitsune Android release-signing identity

**Decision:** Use one Kitsune-owned Android release-signing keystore for the Kitsune release family. The generated keystore is named `kitsune-release-signing.p12`, uses PKCS12, and contains the alias `kitsune-release`. The certificate uses RSA-4096 with SHA256withRSA and a 10,000-day validity period. PKCS12 uses one password for both keystore and private key.

**Reason:** Android updates must be signed by a certificate compatible with the installed application. Replacing or losing this private key after distribution can prevent normal in-place updates.

**Secret names reserved for a future GitHub Actions workflow:**
- `KITSUNE_ANDROID_KEYSTORE_BASE64`
- `KITSUNE_ANDROID_KEYSTORE_PASSWORD`
- `KITSUNE_ANDROID_KEY_ALIAS`
- `KITSUNE_ANDROID_KEY_PASSWORD`

The user confirmed on 2026-12-05 that all four repository secrets have been configured. Their values are not recorded in the notebook. The repository currently has GitLab CI configuration and no `.github/workflows/` workflow, so the secrets are not consumed yet. The generated keystore is PKCS12, not JKS.

**Existing local/inherited signing interface:** `IRONFOX_ANDROID_KEYSTORE`, `IRONFOX_ANDROID_KEYSTORE_PASS_FILE`, `IRONFOX_ANDROID_KEYSTORE_KEY_ALIAS`, and `IRONFOX_ANDROID_KEYSTORE_KEY_PASS_FILE`. Keep the inherited variable names for compatibility, but supply Kitsune paths and the `kitsune-release` alias. The two password-file variables may point to separate one-line files containing the same PKCS12 password.

**Security:** Never commit or document the keystore, its Base64 encoding, or password values. Keep multiple offline backups under the owner's control. The public certificate SHA-256 fingerprint is recorded in the work log for later identity checks: `DC:E4:9E:5A:0A:B9:64:3E:8C:71:E3:FB:7B:D8:C4:0E:CC:90:84:21:1B:55:D7:EC:86:3E:09:AB:B9:85:A5:38`.

**Implementation status:** `scripts/sign.sh` now passes `--ks-type='PKCS12'` to `apksigner` for APK signing (commit `2f76e36eb7ab490a5f29cf94db10152f4c8b5977`). Bundletool uses the pinned JDK's default KeyStore type and still requires a controlled PKCS12 validation before any AAB/APKS use. The user confirmed all four GitHub Actions secrets are configured, but no workflow consumes them yet.

**Limits:** Keystore generation and Base64 round-trip were verified locally. No APK/AAB has been signed, and no application build has been completed. Before CI signing, wire the configured secrets into a first-party workflow and verify the produced APK certificate fingerprint.


## D-017 — Use ARM64 as the default Kitsune build target

**Decision:** Normal Kitsune device builds target the inherited `arm64` build variant, which maps to Android ABI `arm64-v8a`. Do not build `arm`, `x86_64`, or the multi-ABI `bundle` variant unless explicitly requested.

**Reason:** The primary target device is most comfortable with the 64-bit ARM ABI. The inherited `bundle` target includes ARM64, ARMv7, and x86_64, so it is not equivalent to an ARM64-only APK.

**Validation:** Static inspection of `scripts/build-if.sh` confirms `arm64` maps to `arm64-v8a`, while `bundle` maps to all three ABIs. No APK build has yet been run.


## D-018 — Use a first-party GitHub Actions workflow for the initial ARM64 build

**Decision:** Add `.github/workflows/kitsune-arm64-build.yml` on `dev`. It builds the stable release Fenix APK using `./scripts/get_sources.sh`, `./scripts/prebuild.sh`, and `./scripts/build.sh arm64` inside the existing Fedora container. It does not use the inherited GitLab-only `ci-build.sh` wrapper.

**Signing/security:** The workflow consumes the four configured GitHub secrets only at job runtime, decodes PKCS12 inside the ephemeral container, writes temporary password files with restrictive permissions, and cleans up the signing directory. It verifies the resulting APK's signer fingerprint against the established Kitsune certificate before artifact upload. No signing material is copied into the checkout or uploaded.

**Runner constraints:** Use `ubuntu-24.04`, clean unused hosted-runner software, and fail before source acquisition unless at least 45 GiB free disk remains. The job timeout is six hours. Only the `arm64-v8a` ABI is built.

**Validation status:** Workflow YAML parsed; host and container Bash blocks passed `bash -n`. The workflow has not run; no APK exists from this workflow. The GitHub connector has no dispatch action, and no run was visible after the workflow commit. Manual dispatch may be required.


### D-018 implementation follow-up — CI environment initialization

- The workflow must export `IRONFOX_CI=1` inside the Fedora container before any inherited script sources `env.sh`. Without it, `env_common.sh` defaults to local-contributor mode and attempts to configure a pre-commit hook during source acquisition.
- This flag selects the inherited CI behavior and prevents contributor-only hook setup. It does not skip source acquisition, prebuild, compilation, APK signing, or certificate verification.
- The omission caused run #1 (`47456694444`) to fail before prebuild. Corrected in commit `37e808f47ee46fcc78963b60c84cbef4f678f9fa`; run #2 (`47457811599`) is in progress. No build success is claimed yet.


### D-018 implementation follow-up — avoid GitLab-only CI initialization

- Do not set `IRONFOX_CI=1` in the GitHub Actions workflow: the pinned inherited `scripts/env.sh` accepts only `IRONFOX_CI_TYPE=gitlab` and requires GitLab environment variables.
- Instead, the workflow creates `build/set-hook` before source acquisition. Both inherited hook-install call sites check this marker, allowing the one-shot CI checkout to skip contributor hook installation without activating GitLab-specific CI setup.
- Run #2 (`47457811599`) failed on the missing CI type. Corrected in workflow commit `ca349b5f045167c4da01f81a9c2ef132095f9203`; run #3 (`47458203646`) is active.


- Run #3 (`47458203646`) is using the marker-based hook suppression correction. Runner cleanup and Fedora image creation have succeeded; source acquisition/prebuild/ARM64 compile/sign is active. No artifact or signing verification is claimed yet.

## D-019 — Permit Kitsune display names in inherited build validation

**Decision:** Keep the user-facing `IRONFOX_NAME` values as `Kitsune` and `Kitsune Nightly`, and update the inherited `scripts/build-if.sh` validation allow-list to accept those names alongside `IronFox` and `IronFox Nightly`.

**Reason:** The inherited validator was hard-coded to upstream branding and rejected the fork's intentional channel names after successful source acquisition and prebuild. `IRONFOX_NAME` is computed as a read-only value in `env_common.sh`, so overriding it in the workflow is not a safe workaround.

**Scope:** Only the accepted display-name values and validation message change. Release channel checks, package IDs, build targets, source preparation, signing, and certificate verification remain intact.

**Evidence:** Run #3 (`47458203646`, job `145476903781`) terminated at this validation with exit code 1. Correction: `7dc8d5a8091083a0cd1961954cfd1a4f62cad35f`. A new workflow trigger was committed as `4e1fe2ffdf23013d40ba74f5e9f51cd9728c5f4f`; build outcome remains pending.


## D-020 — Keep the GitHub Actions Android artifact strictly ARM64-only

**Decision:** The production build workflow invokes only `./scripts/build.sh arm64` and must produce an APK whose native library directories contain exactly `arm64-v8a`. Do not add `arm`, `x86_64`, or `bundle` targets to the default workflow.

**Reason:** The device target requires the 64-bit ARM Android ABI only. A multi-ABI bundle is not an acceptable substitute for the smaller single-ABI APK.

**Enforcement:** Existing source configuration maps `arm64` to `arm64-v8a`, narrows the Fenix Gradle ABI include list to that ABI, and disables universal APK generation. The GitHub Actions workflow additionally inspects the built APK's `lib/` entries and fails if the set is not exactly `arm64-v8a`.

**Related CI safety:** The workflow caches only the Gradle user home, not source trees, build objects, or secrets. Build output is retained as a short-lived failure diagnostic. These changes do not alter Gecko, release optimization flags, security hardening, or signing identity.


## D-013 — Do not copy IronFox's bundle CI split into the ARM64-only workflow

**Status:** Adopted as a constraint; a future single-ABI handoff remains open for investigation.

**Decision:** Keep the current ARM64 build on one workspace until a dedicated, tested ARM64 GeckoView AAR handoff exists. Do not set the Kitsune build to `bundle` merely to imitate the upstream IronFox CI pipeline.

**Reason:** IronFox's current GitLab CI splits GeckoView and Fenix because its Fenix bundle job consumes GeckoView AAR artifacts for ARM64, ARM, and x86_64. Kitsune's target is exactly one APK ABI, `arm64-v8a`. Current `build-if.sh` only wires the external GeckoView AAR inputs into the fat-AAR/bundle path; a normal ARM64 Fenix build includes GeckoView as a dependency.

**Future option:** Add an explicit single-ABI GeckoView AAR handoff and a Fenix-only consumer mode, then prove that the Fenix stage neither recompiles GeckoView nor packages any other ABI. Keep the source tree/build handoff versioned and checksum-verified.

## D-014 — Align Actions caches with the inherited build paths

**Decision:** Cache only dependency stores using the actual paths defined by `scripts/env_common.sh`, starting with `build/.gradle`, `build/gradle/cache`, and selected Cargo registry/git paths under `build/.cargo`.

**Reason:** The current workflow caches `build/home/.gradle`, but the build explicitly sets `IRONFOX_GRADLE_HOME=build/.gradle`. Therefore the existing cache path misses the configured Gradle user home. Upstream IronFox caches Cargo and Gradle dependency paths, which is a validated pattern to adapt.

**Caution:** Do not cache secrets, prepared source trees, Gecko object directories, or the generated local Maven repository without a separate correctness, trust, and storage review. Respect GitHub's default 10 GB cache allowance and seven-day inactivity eviction.

## D-015 — Evaluate sccache without weakening release settings

**Decision:** Evaluate a pinned sccache version as a compiler cache for supported C/C++ and Rust compiler invocations. Do not change release optimization, inherited Gecko hardening, or disabled Cargo incremental compilation to obtain a faster build.

**Reason:** Mozilla's build documentation supports sccache and reports substantial warm-cache improvements. Kitsune's current mozconfig explicitly disables ccache, so enabling it must be an intentional, tested configuration change. The initial build will be slower while the cache fills.

**Validation required:** Record cold/warm build durations, sccache hit/miss statistics, cache storage size, and verify the resulting APK package identity, sole ABI, signing certificate, and unchanged release configuration.


## D-016 — Preserve hosted-runner headroom and expose build stages

**Decision:** Keep the ARM64 build on one hosted runner and one persistent Fedora container, but expose source acquisition, prebuild, compile/sign, and APK verification as separate GitHub Actions steps. Limit the container to 3 CPUs, 12 GiB RAM, and 14 GiB combined memory+swap on the standard 4-vCPU/16-GiB runner. Cache only the configured Gradle and Cargo dependency stores.

**Reason:** Run #29 failed with GitHub's hosted-runner communication-loss annotation. Its only available build log ended with `Terminated` during native compilation; no compiler failure or explicit OOM evidence exists. Leaving more CPU and memory available to the host is a cautious mitigation while distinct steps improve failure localization. Keeping one runner avoids transferring the huge Gecko source/object tree between jobs.

**Trade-off:** The container may compile more slowly and may hit its own memory cap. That is preferable to allowing the build to consume nearly all host resources and silently take the runner offline. This is not considered a confirmed root-cause fix until a subsequent run records its resource and container diagnostics.

**Cache paths:** `build/.gradle`, `build/gradle/cache`, `build/.cargo/registry`, and `build/.cargo/git`, matching `scripts/env_common.sh`. Do not cache prepared source/object trees, Maven-local outputs, or signing material.


## D-017 — Bound Gecko build parallelism to the container memory budget

**Status:** Accepted; validation pending.

**Context:** ARM64 CI run #31 used a standard 16 GiB GitHub-hosted runner and a 12 GiB Docker memory limit. Mozilla's automatic parallelism detection saw the host's 15.6 GiB RAM and chose four jobs. Resource telemetry then showed the container pinned at 12 GiB through the `libxul.so` link, and Docker reported `OOMKilled=true`.

**Decision:** Set `mk_add_options MOZ_PARALLEL_BUILD=2` in `configs/mozconfigs/build.mozconfig`. This uses Mozilla's documented mozconfig mechanism to prevent host-memory detection from overcommitting the smaller container budget.

**Preserved at the time:** `-O3 -ftree-vectorize`, Rust optimization, security/STL hardening, stripping, pinned source revisions, signing configuration, and ARM64-only APK packaging. Full LTO was initially retained; repeated link OOM evidence later superseded that part of the configuration (see D-021).

**Validation:** Run #34 confirmed Mozilla selected two jobs, but the final `libxul.so` link still exceeded the container memory limit. See D-021 for the evidence-based follow-up.

## D-021 — Disable LTO for Android builds without a real PGO profile

**Context:** ARM64 run #32 (`47633127271`) was OOM-killed while linking `libxul.so` with a 12 GiB container limit. Run #34 (`47645800912`) confirmed `MOZ_PARALLEL_BUILD=2`, but was again OOM-killed at the same link with a 13 GiB limit. Its diagnostics show the container pinned at 13 GiB / 100%, the host's 3 GiB swap exhausted, and Docker reporting `OOMKilled=true`. The linker `basic_ios::clear` message is a downstream symptom.

The run's configure arguments explicitly included `--enable-lto=full`; the environment and compiler flags also included `MOZ_LTO=full` and `-flto=full`. No `--enable-profile-use` or `--enable-profile-generate` argument was present, so this was not a profile-driven PGO build even though `MOZ_PGO=1` appeared in the configure environment.

**Decision:** Do not force LTO for Kitsune Android builds until a real, validated PGO profile-use pipeline exists. Remove `-flto=full` from the inherited compiler-flags default in `scripts/env_common.sh`, and remove the explicit `--enable-lto=full` / `MOZ_LTO=full` settings from `configs/mozconfigs/build.mozconfig`. Keep Mozilla's default LTO-disabled behavior when no LTO option is supplied.

**Reason:** Mozilla's Android build-system decision (Bug 1530057) disabled LTO for non-PGO Android opt builds after measuring a 70–90% build-time regression; shipping PGO builds use LTO with profile data. The pinned Firefox 161.0.1 `lto-pgo.configure` only enables LTO when an LTO option/environment value is supplied, so removing the forced settings disables the memory-intensive link-time optimization rather than silently selecting ThinLTO.

**Preserved:** `-O3 -ftree-vectorize`, Rust `opt-level=3`, stack-clash protection, stack protector, zero-initialized automatic variables, overflow checks, STL hardening, stripping, source pins, signing identity, and the sole `arm64-v8a` ABI.

**Runner policy:** Restore Docker limits to 3 CPUs, 12 GiB RAM, and 14 GiB combined memory+swap to preserve host headroom. Keep Gecko parallelism at two jobs. Do not raise limits again unless fresh telemetry justifies it.

**Validation required:** Run #37 must show no `-flto`/LTO enablement in the effective configure/compiler flags, complete the `libxul.so` link, then reach APK signing and verify package ID, sole ABI, release certificate fingerprint, and SHA-256. This change is not considered successful until the hosted run confirms those checks.
