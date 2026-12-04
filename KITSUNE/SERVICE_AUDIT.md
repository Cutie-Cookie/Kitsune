# External services and endpoint audit

## Current Kitsune-facing destinations

| Purpose | Current configured value | Status |
| --- | --- | --- |
| Repository / project URL | `https://github.com/Cutie-Cookie/Kitsune` | Interim project home |
| Support URL | Kitsune GitHub repository root | Interim; configure a dedicated issue/support destination later |
| Help/FAQ URL | Kitsune `README.md` on `dev` | Interim documentation destination |
| Releases URL | `https://github.com/Cutie-Cookie/Kitsune/releases` | Repository page; no Kitsune release automation assumed |
| Git repository | `github.com:Cutie-Cookie/Kitsune.git` | Source URL |
| Update manifest fallback | Kitsune repository root | Not a valid update manifest; updater is disabled in release and nightly configs |
| Default DoH provider | `https://dns.quad9.net/dns-query` | Retained third-party DNS provider; evaluate separately |

## Proposed update asset conventions

Stable release tag: `v<version>`. Expected assets follow the `kitsune-<version>-<abi>.apk` naming pattern, plus `kitsune-<version>.apks`.

Nightly tag: `nightly-<version>`. Expected assets follow the `kitsune-nightly-<version>-<abi>.apk` naming pattern, plus `kitsune-nightly-<version>.apks`.

These conventions are placeholders in `templates/updates*.json`. They become real only after release automation uploads those exact assets and a correctly formatted manifest is hosted. Keep the updater disabled until that is complete and tested.

## Inherited IronFox service references to review

`configs/phoenix/ironfox.cfg` and related upstream configuration still contain IronFox-named preference keys and service references, including captive-portal and asset-host endpoints such as `captive.ironfoxoss.org` and `assets.ironfoxoss.org`.

Do not blindly remove or redirect them. First identify the feature using each endpoint, what information is sent, whether it is a privacy/security dependency, whether it is required for content blocking or network handling, who operates the service, and what a safe fallback should be.

## Required release checklist

- Inventory all URLs and domains in Phoenix config, updater code, patches, and build templates.
- Classify each endpoint as Mozilla, IronFox, third-party provider, or Kitsune-owned.
- Confirm whether each endpoint is still needed and whether reuse is permitted.
- Provide a first-party update manifest and release download locations.
- Configure reproducible signing and protect private signing material outside Git.
- Test update discovery, signature verification, rollback/version-code behavior, and failure cases.
- Re-enable the updater only after the complete pipeline is live.