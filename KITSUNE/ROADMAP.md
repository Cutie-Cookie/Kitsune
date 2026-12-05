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
- The repository still has no GitHub Actions workflow. The inherited `env_ci.sh` contains IronFox-specific paths/alias, and `ci-build.sh` rejects Fenix builds outside the upstream official repository.
- The APK signing command now explicitly selects PKCS12 in `scripts/sign.sh` (commit `2f76e36eb7ab490a5f29cf94db10152f4c8b5977`); it still needs a signed-artifact test.
- Next: implement a first-party GitHub Actions build/sign workflow, explicitly target `arm64` / `arm64-v8a`, securely materialize the PKCS12 keystore and password files, and validate a signed test APK. Do not distribute signed builds until the certificate fingerprint and update-signing continuity are verified.


### ARM64 build target — 2026-12-05

- Default device APK target is `arm64` / `arm64-v8a` only. Other ABI targets and the multi-ABI `bundle` are out of scope unless separately requested.
- Build remains blocked on first-party Actions runner/workflow setup and sufficient disk: the documented build estimate is approximately 50 GB free per variant.
