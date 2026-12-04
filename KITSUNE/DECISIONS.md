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