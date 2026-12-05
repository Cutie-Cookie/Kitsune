# Kitsune project notebook

This directory is the project's persistent planning and handoff record. It lives on the `kitsune/plan` branch.

**Read this directory before making any further source changes.** It is the canonical place for project intent, technical decisions, architecture notes, the work history, validation records, and standing rules.

## Read order

1. `RULES.md` — rules that apply to all future work.
2. `PROJECT_PLAN.md` — purpose, goals, and project scope.
3. `IDENTITY.md` — app identity, package IDs, naming, and visual direction.
4. `ARCHITECTURE.md` — repository structure and build pipeline.
5. `DECISIONS.md` — decisions already made and why.
6. `FILE_MAP.md` — paths changed and what each path controls.
7. `SERVICE_AUDIT.md` — URLs, external services, and migration considerations.
8. `TESTING.md` — validation and build instructions.
9. `ROADMAP.md` — planned work and priorities.
10. `WORK_LOG.md` — chronological history of completed actions and commits.

## Branch responsibilities

- `dev` is the source/integration branch for Kitsune code changes.
- `kitsune/plan` is the durable project notebook. It contains these documents and is kept synchronized with the source branch when the notebook is updated.
- Keep planning/history changes in this directory; do not bury project decisions in chat alone.

## Documentation rule

Every work session that changes or investigates the project must be recorded here. Update `WORK_LOG.md` with the date, exact commit IDs, paths inspected or changed, purpose, validation performed, and results. Update `DECISIONS.md`, `FILE_MAP.md`, `TESTING.md`, and `ROADMAP.md` whenever the corresponding facts change. Never record private personal information, credentials, secrets, or unrelated conversation details.

## Current source reference

- Repository: https://github.com/Cutie-Cookie/Kitsune
- Working source branch: `dev`
- Planning branch: `kitsune/plan`
- Source version inherited at the start of the rebrand: IronFox / Gecko `161.0.1`
- Current source branch head recorded in this notebook: `c1bf51003ea52094c64ed42b016072fefbc4b3d4`

Treat GitHub branch heads as mutable. Always verify the current branch and commit before applying a change; update this notebook after it.

## CI runtime and ABI investigation — 2026-12-05

### ARM64 scope verified
- .github/workflows/kitsune-arm64-build.yml invokes exactly ./scripts/build.sh arm64; it does not invoke arm, x86_64, or bundle.
- scripts/build-if.sh maps arm64 to IRONFOX_TARGET_ABI=arm64-v8a and IRONFOX_TARGET_RUST=arm64.
- prep_fenix() rewrites Fenix app/build.gradle ABI includes to exactly ${IRONFOX_TARGET_ABI} and disables universal APK generation for non-bundle builds.
- configs/mozconfigs/targets/arm64.mozconfig sets --target=aarch64-linux-android and --disable-android-bundle.
- Conclusion: the Android app package is configured for arm64-v8a only. Host build tools and architecture-neutral Gradle dependencies are not additional Android APK ABIs.

### Runtime and failure evidence
- Run 47517852993 (run #24, commit 05a053ae4f76b4bf07379941bb559a40b8a47efc) started 2026-12-05T12:06:12Z and ended 2026-12-05T14:02:25Z with failure: approximately 1 hour 56 minutes.
- GitHub job endpoint reports failure, but step metadata remains inconsistent (the main build step shows in_progress) and job-log download returned HTTP 404 / BlobNotFound. The exact final failing command cannot be established; do not guess.
- Each fresh runner currently performs disk cleanup, rebuilds the Fedora container with docker build --pull, runs Fedora dnf update/install from Containerfile, reacquires sources, prebuilds, compiles Gecko/Fenix and signs. No persistent Docker layer cache is configured.
- Although source acquisition uses external/downloads/ as temporary staging, scripts/get_sources-if.sh removes that directory at the end of acquisition. Persisting it between runs would therefore provide no useful cache hit without changing upstream download behavior; this optimization is intentionally not applied.
- configs/mozconfigs/build.mozconfig explicitly sets --without-ccache, clears CCACHE and disables Cargo incremental compilation. Mozilla documents sccache as a compiler cache for C/C++ and Rust; warm-cache gains can be substantial, but the initial build is slower. Enabling it requires pinned, validated configuration.
- Gradle user-home dependencies are not persisted. HOME points into workspace build/home, so Gradle caches can be persisted between trusted dev pushes.

### CI optimization status
1. **Applied:** bounded Actions cache for `build/home/.gradle/`, keyed by pinned source versions and Gradle build/wrapper metadata. It is scoped to the trusted `dev` workflow and contains no signing or Safe Browsing material.
2. **Applied:** per-stage UTC timestamps and durations for source acquisition, prebuild, and ARM64 compilation/signing; build output is tee'd to a failure-only, three-day diagnostic artifact.
3. **Applied:** post-build APK inspection now rejects any native ABI set other than exactly `arm64-v8a`.
4. **Deferred:** external/downloads caching is not useful as written because the source-acquisition script deletes its temporary downloads directory at completion. Do not change upstream cleanup behavior just to force a cache.
5. **Next:** build a versioned Fedora builder image in GHCR only when Containerfile changes and pin it by immutable digest; separately evaluate bounded Mozilla sccache keyed by Gecko revision, target, mozconfig, toolchain, and compiler flags. Preserve release optimizations, hardening, and privacy/security settings.
6. Do not cache prebuild-mutated Gecko source or object directories until correctness and disk usage are proven.

The workflow changes were committed to `dev` as `74c01c1f9e9a40567295485bf660f735661dc9eb` and `bdf4c70d03ac746493106077493f0ee2c9529019`. Run #26 (`47529156191`) was triggered by the latter and was pending when this note was written. No APK, compilation, signature, or artifact success is claimed.
