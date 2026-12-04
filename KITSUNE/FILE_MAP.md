# Source change map

All paths below are source files on `dev`, not files in this planning folder. Internal directory and patch filenames still say `ironfox` because those are inherited source-layout paths.

## Current code changes

| Path | Change |
| --- | --- |
| `README.md` | Replaced the IronFox project landing page with a Kitsune overview, package IDs, source/build explanation, attribution, and links to the planning branch. |
| `patches/gecko-overlay/ironfox/ironfox.configure` | Set release/nightly app-ID constants, Kitsune vendor/support/repository/release destinations, Kitsune help text, and a non-IronFox updater fallback. |
| `scripts/env_common.sh` | Changed the computed release/nightly display names to Kitsune and Kitsune Nightly. |
| `configs/mozconfigs/branding/common.mozconfig` | Changed distribution ID, vendor, and source-repository metadata to Kitsune/GitHub. |
| `configs/mozconfigs/branding/ironfox.mozconfig` | Changed visible release app name/remoting name to Kitsune and disabled the inherited updater. |
| `configs/mozconfigs/branding/ironfox-nightly.mozconfig` | Changed visible nightly app name/remoting name to Kitsune Nightly and disabled the inherited updater. |
| `patches/fenix-ironfox-branding.patch` | Added the actual Fenix Gradle package-ID/channel-suffix changes and changed the Fenix shared-user namespace to Kitsune. |
| `scripts/patches.yaml` | Updated the registry entry so the Fenix branding/package-identity patch describes its Kitsune purpose. |
| `patches/gecko-overlay/ironfox/branding/ironfox/configure.sh` | Changed stable Gecko display/remoting names to Kitsune. |
| `patches/gecko-overlay/ironfox/branding/ironfox-nightly/configure.sh` | Changed nightly Gecko display/remoting names to Kitsune Nightly. |
| `patches/gecko-overlay/ironfox/branding/ironfox/locales/en-US/brand.properties` | Changed stable English brand strings to Kitsune. |
| `patches/gecko-overlay/ironfox/branding/ironfox-nightly/locales/en-US/brand.properties` | Changed nightly English brand strings to Kitsune Nightly. |
| `patches/gecko-overlay/ironfox/branding/ironfox/locales/en-US/brand.ftl` | Changed stable English Gecko brand/vendor strings to Kitsune. |
| `patches/gecko-overlay/ironfox/branding/ironfox-nightly/locales/en-US/brand.ftl` | Changed nightly English Gecko brand/vendor strings to Kitsune. |
| `templates/updates.json` | Changed the release manifest key and proposed asset URLs to `dev.kitsune.browser` and Kitsune GitHub Releases paths. |
| `templates/updates-nightly.json` | Changed the nightly manifest key and proposed asset URLs to `dev.kitsune.browser.nightly` and Kitsune GitHub Releases paths. |

## Source identity mapping

| Purpose | Value |
| --- | --- |
| Release Android application ID | `dev.kitsune.browser` |
| Nightly Android application ID | `dev.kitsune.browser.nightly` |
| Debug Android application ID | `dev.kitsune.browser.debug` |
| Beta Android application ID | `dev.kitsune.browser.beta` |
| Shared-user ID value | `dev.kitsune.browser.sharedID` |
| Release display name | `Kitsune` |
| Nightly display name | `Kitsune Nightly` |
| Vendor | `Kitsune` |
| Release manifest key | `dev.kitsune.browser` |
| Nightly manifest key | `dev.kitsune.browser.nightly` |

## Follow-up areas not changed by this identity pass

- Launcher/adaptive/notification icons and splash artwork still need to be migrated to the Kitsune asset set.
- Localized onboarding strings outside the English Gecko brand resources need a careful translation sweep.
- `configs/phoenix/ironfox.cfg` has inherited preference names and IronFox service references that require a separate service audit.
- Inherited internal namespaces and paths remain unchanged intentionally.