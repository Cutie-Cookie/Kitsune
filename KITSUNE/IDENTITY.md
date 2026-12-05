# App identity and branding

## Public identity

- Product name: **Kitsune**.
- Stable channel display name: **Kitsune**.
- Nightly channel display name: **Kitsune Nightly**.
- Release application ID: `dev.kitsune.browser`.
- Nightly application ID: `dev.kitsune.browser.nightly`.
- Debug application ID: `dev.kitsune.browser.debug`.
- Beta application ID: `dev.kitsune.browser.beta`.
- Fenix release/beta shared-user ID value: `dev.kitsune.browser.sharedID`.
- Vendor name: `Kitsune`.
- App/remoting names: `kitsune` and `kitsune-nightly`.

Package IDs are the initial project choice, not proof of domain ownership or guaranteed global uniqueness. Confirm this before release. After release, do not change them without an explicit migration plan.

## Install behavior

Kitsune's new package IDs intentionally differ from IronFox's IDs. A Kitsune APK therefore installs as a separate application; it cannot update or replace an existing IronFox installation. Data and settings will not automatically migrate.

## Visual identity

- Mascot: white kitsune/fox face, sleepy or mischievous expression, pink/red facial markings, spirit-flame and sparkle motifs.
- Main application UI background direction: midnight navy.
- Launcher icon background: exact `#010101`, implemented as the adaptive-icon background layer rather than baked into the foreground PNG.
- Primary foreground: white.
- Accent: spirit pink.
- Secondary accent: lavender.
- General style: clean, atmospheric, soft contrast, readable controls; avoid noisy or childish visual clutter.

Keep launcher, round launcher, monochrome/adaptive icon, notification, onboarding, about, and store artwork consistent. Replace inherited IronFox artwork only with the approved Kitsune artwork supplied for the repository; do not invent paths or silently substitute unrelated artwork.

## Implementation notes

- `patches/gecko-overlay/ironfox/ironfox.configure` sets the Kitsune `IRONFOX_APP_ID` constant for release and nightly.
- `patches/fenix-ironfox-branding.patch` modifies the actual Fenix Gradle `applicationId` and channel suffixes in the downloaded Firefox source.
- `configs/mozconfigs/branding/*.mozconfig` sets the visible names and disables the inherited updater.
- `patches/gecko-overlay/ironfox/branding/ironfox*/` provides English Gecko brand strings and remoting/display names.
- `scripts/env_common.sh` provides the Kitsune release/nightly display name used by prebuild substitutions.
- `templates/updates.json` and `templates/updates-nightly.json` use the Kitsune package IDs.

## Launcher and notification icon implementation

The supplied root files app.png and notification.png are source inputs only. They are processed into Android resources and removed from the repository root after integration.

- The launcher artwork is split into a transparent foreground and a separate exact #010101 adaptive-icon background. The extracted art is centered in a 64 dp square inside Android's 108 dp adaptive-icon canvas, staying inside the 66 dp safe zone without cropping.
- Density-specific foreground resources are under patches/fenix-overlay/app/src/main/res/drawable-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher_foreground.png.
- Matching all-white alpha-mask resources provide the Android 13 themed-icon layer through ic_launcher_monochrome.png in the same density folders.
- Default and round legacy launcher fallbacks are supplied for debug, release, nightly, and beta under their channel-specific mipmap density folders. The private-tab shortcut also uses the Kitsune foreground/background and has matching legacy density fallbacks.
- The release adaptive-icon background and private shortcut share the #010101 background; prebuild normalizes the corresponding main, debug, nightly, and beta source-set colors. Debug's adaptive XML explicitly includes the monochrome layer too.
- Standard Fenix notifications use R.drawable.ic_status_logo. The transparent white glyph is trimmed to its nontransparent bounds, normalized to white RGB while retaining alpha, and placed on a square density-sized canvas. Its resources replace the upstream vector at the same resource name.
- The app-icon picker default preview points to R.drawable.ic_launcher_foreground so its preview uses the same Kitsune artwork.

These integrations have received static source/resource inspection only. Android rendering, launcher-mask behavior, themed-icon appearance, and status-bar sizing still require device/runtime verification. Alternative icon-picker choices and splash/store artwork are not all rebranded by this pass.

## Names intentionally retained internally

The repository still uses inherited names such as `IRONFOX_*` build variables, `IFConstants`, `org.ironfoxoss.core`, `browser.ironfox.*` preferences, `ironfox/` overlay directories, and `fenix-ironfox-*` / `gecko-ironfox-*` patch filenames. These are implementation interfaces and source-layout names, not the Android app ID or visible product name. Rename them only through a separate, complete compatibility-aware refactor.

## Browser compatibility identity

The Gecko user-agent brand remains Firefox deliberately for web compatibility. Do not change it merely to advertise Kitsune; a custom user-agent policy requires a separate compatibility and fingerprinting review.

## Private-browsing notification icon

- The persistent private-browsing notification is owned by Android Components' private-mode feature, not Fenix's standard notification builder.
- The pinned Firefox/Gecko source revision `33d569888c777e03a147c8318550602589eca55d` has Fenix call `iconsR.drawable.mozac_ic_private_mode_fill_24` from `PrivateNotificationService.kt`.
- The Android Components overlay replaces that exact resource with a Kitsune bitmap-backed drawable. The supplied `privacy(0).png` is stored as `kitsune_private_notification_source.png` under `drawable-nodpi`; a layer-list constrains it to a 24dp square notification canvas while retaining the source RGBA alpha.
- This changes only the persistent private-browsing notification glyph. It does not change the normal `ic_status_logo` notification icon, launcher icon, private-tab launcher shortcut, notification text, actions, or service behavior.
- The bitmap is not resampled or alpha-trimmed in the repository; the drawable wrapper scales the original square source to the standard 24dp icon canvas. Android 13/System UI rendering and actual visible-glyph sizing still require runtime verification.
