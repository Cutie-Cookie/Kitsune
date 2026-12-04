# Project plan

## Purpose

Kitsune is an independent Android browser fork built on the existing IronFox and Mozilla Firefox for Android source stack. Its purpose is to create a distinct browser product and identity while retaining the Gecko engine, GeckoView integration, and inherited privacy/security hardening.

**Kitsune is not a new browser engine.** The project must continue using and maintaining its existing Firefox/Gecko foundation rather than attempting to implement a browser engine from scratch.

## Product goals

1. Establish a recognizable Kitsune identity in the app package, display name, settings/about screens, update metadata, and visual assets.
2. Preserve the existing Gecko/GeckoView engine, Android Components, Fenix foundation, build system, and useful IronFox hardening.
3. Keep privacy and security behavior explicit, testable, and documented. Do not weaken protections merely to simplify branding.
4. Separate Kitsune infrastructure from IronFox infrastructure before public distribution: repository references, support destinations, update hosting, release automation, signing, and service endpoints.
5. Keep the project maintainable by using the upstream overlay and patch architecture, keeping changes small, and documenting every material decision.
6. Produce reliable Android builds for the supported architectures only after source changes and release infrastructure have been validated.

## Platform and base

- Platform: Android.
- Application foundation: Fenix / Firefox for Android.
- Engine: Mozilla Gecko, embedded through GeckoView.
- Upstream privacy/security baseline: IronFox, itself derived from Mull and Firefox for Android.
- Source acquisition: pinned source repositories and toolchains downloaded into `external/` by the repository scripts.

## Package identity

- Release: `dev.kitsune.browser`.
- Nightly: `dev.kitsune.browser.nightly`.
- Debug: `dev.kitsune.browser.debug`.
- Beta variant: `dev.kitsune.browser.beta`.
- Shared-user namespace configured for the Fenix release/beta variants: `dev.kitsune.browser.sharedID`.

These are the initial chosen identifiers. Confirm namespace availability and distribution requirements before publishing. Once a public release ships, changing the application ID would break normal in-place Android updates; treat it as a permanent compatibility decision.

## Non-goals

- Do not build a browser engine from scratch.
- Do not replace Gecko with WebView or another engine as a shortcut.
- Do not remove inherited hardening without a documented security/compatibility reason.
- Do not publish releases or enable the updater before signing, update metadata, hosting, and release automation are ready.
- Do not blindly rename every `ironfox` internal symbol, directory, patch filename, Gradle group, or preference key. Separate external product identity from internal inherited implementation names.

## Product experience direction

The visual direction is a white kitsune/fox mascot with a sleepy or mischievous expression, spirit-pink accents, and a midnight-navy base with white and lavender secondary tones. Keep the interface calm, clear, and restrained. The mascot and color direction are branding assets, not a reason to alter browser functionality.

## Success criteria

- Release and nightly packages have the intended, distinct application IDs.
- The app consistently displays Kitsune branding across the important English-language surfaces and launcher assets.
- Builds continue to use the pinned Gecko/GeckoView source and existing hardening.
- No updater request is sent to IronFox infrastructure by default.
- Support, update, release, and third-party service endpoints are intentionally configured and documented.
- The build and validation process is reproducible and documented.
- The source tree retains proper upstream licenses and attribution.