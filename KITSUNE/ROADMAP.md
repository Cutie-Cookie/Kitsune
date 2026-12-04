# Roadmap

Priorities are ordered by dependencies, not by visual appeal.

## P0 — Stabilize the new identity

- [ ] Verify the Kitsune Fenix package-ID patch applies cleanly to the pinned Gecko/Fenix revision.
- [ ] Verify release/nightly Gradle application IDs match `IRONFOX_APP_ID` and update-manifest keys.
- [ ] Check package namespace availability and make the final app-ID decision before any public release.
- [ ] Validate the custom shared-user ID behavior; decide whether to keep it or remove shared-user functionality.
- [ ] Audit the app label, about screen, settings strings, onboarding strings, and all supported locales for remaining user-visible IronFox branding.
- [ ] Replace launcher, adaptive, monochrome, notification, splash, and store assets with the approved Kitsune fox identity.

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