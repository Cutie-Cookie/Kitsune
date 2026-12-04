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