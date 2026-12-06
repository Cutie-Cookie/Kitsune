# Repository architecture

## Core design

Kitsune retains the original IronFox build architecture. The Git repository contains the build scripts, configuration, patches, and overlay files. Firefox/Gecko sources, Android Components, Application Services, Glean sources, and toolchains are downloaded at pinned revisions into an ignored `external/` directory.

That is intentional: the checked-in repository is not a complete local copy of the Gecko engine. `scripts/get_sources.sh` retrieves the pinned upstream sources. There is no requirement or plan to create a replacement engine.

## Important repository paths

| Path | Purpose |
| --- | --- |
| `scripts/` | Source acquisition, environment setup, patch application, build, lint, and CI helpers |
| `configs/mozconfigs/` | Mozilla/Gecko and Android build configuration, including release/nightly branding |
| `configs/phoenix/` | Phoenix browser preference and policy configuration |
| `patches/` | Patch files and overlay trees applied to downloaded source repositories |
| `patches/fenix-overlay/` | Fenix/Firefox-for-Android source overlay |
| `patches/gecko-overlay/` | Gecko/GeckoView and shared Android core overlay |
| `patches/a-c-overlay/` | Android Components overlay |
| `patches/a-s-overlay/` | Application Services overlay |
| `templates/` | Generated release and nightly update-manifest templates |
| `external/` | Downloaded external source trees and toolchains; not version-controlled |
| `build/` | Build/cache working data; not version-controlled |
| `outputs/` | Generated APK/AAB/AAR outputs; not version-controlled |

## Source lifecycle

1. `./scripts/get_sources.sh` downloads the pinned sources and toolchains.
2. `./scripts/prebuild.sh` applies patches, overlays, and required source preparation.
3. `./scripts/build.sh arm64` or another supported variant performs the build.

Important: run prebuild once against a fresh source tree. The preparation process changes downloaded sources in place; do not rerun it against an already prepared tree. Re-fetch a clean source tree when you need to start preparation again.

## Build variants

- `arm` — 32-bit ARM APK.
- `arm64` — 64-bit ARM APK.
- `x86_64` — x86_64 APK.
- `bundle` — Android App Bundle and packaged APK outputs.

The upstream contribution guide estimates roughly 50 GB of free disk space per build variant due to source downloads, toolchains, and caches. Docker or Podman through `./scripts/run-container.sh` is the recommended isolated build path.

## Patch/overlay approach

Prefer overlays for replacement or added files. Keep patches focused on the smallest required source changes. Avoid broad `sed` substitutions except when there is no maintainable alternative. Register patches in `scripts/patches.yaml` so their purpose and effect are recorded.

## CI and repository hosting

The upstream project identifies GitLab as its canonical development home and mirrors source to GitHub. This fork is being worked through its GitHub repository. The inherited GitLab CI configuration and upstream publishing jobs are not a Kitsune release pipeline. The fork's contributor pipelines do not provide the official large-runner Android release build.

GitHub Actions, release automation, signing, update-manifest hosting, and artifact publication need an intentional Kitsune implementation. Do not assume the inherited IronFox CI can publish Kitsune.

## Security boundary

Never commit signing keys, keystores, passwords, tokens, or build credentials. Keep build outputs and external source trees out of source control.

## CI build decomposition and performance research — 2026-12-05

### What upstream IronFox actually does

The public `ironfox-oss/IronFox` GitHub mirror exposes the same build scripts and an upstream `.gitlab-ci.yml`. Its official GitLab pipeline is more structured than the first Kitsune GitHub Actions workflow:

- A lightweight lint job runs before the expensive builds.
- A dedicated container-image job builds and publishes the Fedora builder image only when the Containerfile or CI configuration changes; later build jobs consume that image rather than rebuilding all packages every run.
- `build-geckoview` runs a parallel architecture matrix and has a two-hour job timeout.
- `build-fenix` depends on the GeckoView job artifacts and has a three-hour timeout.
- The GitLab pipeline caches Cargo registry state and Gradle dependency state, including `build/.cargo/registry/{index,cache}`, `build/.cargo/git/db`, `build/.gradle/caches`, and `build/gradle/cache`.
- The upstream `scripts/ci-build.sh` has project-specific source acquisition and prebuild targets, and separates GeckoView from Fenix for its official CI flow.

The upstream GeckoView/Fenix split is specifically coupled to its bundle build: the Fenix job targets `bundle` and downloads GeckoView AARs for ARM64, ARM, and x86_64 before assembling the multi-ABI build. That is not directly reusable for Kitsune's strict single-ABI APK requirement.

### Why a direct multi-job copy is not safe for Kitsune ARM64

- `scripts/build-if.sh` supports the `geckoview` project target, but its ordinary Fenix dependency graph includes GeckoView.
- The separate GeckoView AAR inputs (`IRONFOX_GECKOVIEW_AAR_ARM64`, etc.) are consumed by the fat-AAR/bundle path. The current normal `arm64` Fenix path does not have a verified switch to consume a separately built single-ABI AAR instead of building GeckoView in its own source/object tree.
- Setting the build target to `bundle` to reuse the upstream split would build multiple ABIs and is prohibited for Kitsune's device build.
- Splitting source acquisition/prebuild and compilation into separate GitHub-hosted jobs would require transferring a very large prepared source tree and/or object directory. GitHub-hosted jobs use fresh VMs, so the workspace does not persist automatically. Large artifact transfers can cost more time than they save.
- Do not upload the entire prepared Gecko source tree as a routine workflow artifact, and do not assume GitHub Actions cache is suitable for arbitrary multi-tens-of-gigabytes source/object trees.

### Safe near-term design

Keep source acquisition, prebuild, native compilation, Fenix packaging, signing, and verification on one runner/workspace for now, but make them independently visible GitHub Actions steps or well-defined logged sub-stages. This preserves the mutated source tree and build outputs without cross-job transfer. It also makes normal script failures attributable to a stage. It cannot by itself recover logs after a hard runner/VM loss; the runner resource log and artifact upload remain useful for that case.

A future true GeckoView/Fenix multi-job split is possible only after adding and testing an explicit single-ABI GeckoView AAR handoff in the build scripts. Such a change must preserve the exact `arm64-v8a` output and prove that the Fenix job does not silently rebuild or package another ABI.

### Important cache-path correction

Inspection of the current `scripts/env_common.sh` on `dev` confirms these defaults:

- Gradle user home: `build/.gradle` (`IRONFOX_GRADLE_HOME`).
- F-Droid Gradle wrapper cache: `build/gradle/cache` (`IRONFOX_GRADLE_CACHE`).
- Local Maven repository: `build/.m2/repository` (`IRONFOX_MAVEN_LOCAL`).
- Cargo home: `build/.cargo` (`IRONFOX_CARGO_HOME`).

The current workflow's Actions cache path `build/home/.gradle` is not the configured Gradle user home. The workflow sets `HOME=build/home`, but the build scripts explicitly pass `-Dgradle.user.home=build/.gradle`; therefore the existing cache path misses the main Gradle dependency cache. Correct this after the currently active run completes so the run is not cancelled by a new push.

Align cache paths with the actual script variables and the upstream cache strategy. Start with Gradle dependency caches and Cargo registry/git caches; verify cache-hit size and restore/save timings. Do not cache the generated local Maven repository or prepared source/object directories without a versioning and correctness design.

### Compiler cache

Mozilla's Firefox build documentation supports sccache via `ac_add_options --with-ccache=sccache`. Mozilla documents hot-cache compilation gains that can reach roughly 2–3x for supported C/C++ compilation, with the initial cache fill slower. sccache also supports Rust compilation with important constraints.

Kitsune's current `configs/mozconfigs/build.mozconfig` explicitly uses `--without-ccache`, clears `CCACHE`, and disables Cargo incremental compilation. These settings must be understood before introducing sccache. A proposed experiment should use a pinned sccache version, preserve release optimization and all privacy/security hardening, keep Cargo incremental disabled, enable only the compiler cache, and report cache hit/miss statistics. Validate C/C++ and Rust coverage separately; some Rust crates/linker/proc-macro invocations are not cacheable.

sccache has a GitHub Actions cache backend (`SCCACHE_GHA_ENABLED=on`). GitHub's default repository cache allowance is 10 GB with seven-day inactivity eviction; larger quotas can incur storage charges. Cache keys/prefixes must separate incompatible Gecko revisions, target ABI, mozconfig, toolchain/compiler versions, and release configuration. Never store secrets in any cache.

### Builder image and runner sizing

The current workflow rebuilds the Fedora toolchain image each run with `docker build --pull`; the Containerfile performs a Fedora refresh and installs the build packages. Upstream IronFox instead builds/publishes the image as a separate CI job only when its definition changes. Kitsune should adopt a versioned GHCR builder image pinned by immutable digest, with an intentional scheduled/manual refresh process for security updates, rather than reinstalling the full toolchain every build.

GitHub's current standard runner reference lists public-repository Ubuntu runners as 4 vCPU, 16 GB RAM, and 14 GB SSD. Public repositories can use standard hosted runners without per-minute charges. Larger runners require Team/Enterprise Cloud and are billed even for public repositories; examples include 8 vCPU/32 GB/300 GB and 16 vCPU/64 GB/600 GB. Treat larger runners as an optional paid path, not a free upgrade.

### Current active validation

- Run #29 (`47546861904`) on commit `c1bf51003ea52094c64ed42b016072fefbc4b3d4` was still in progress during this investigation.
- No source workflow changes were made during this investigation so that the active run would not be cancelled.
- Next implementation order: correct the Gradle/Cargo cache paths; version and pin the builder image; then prototype sccache and measure the cold and warm builds. Revisit a multi-job GeckoView/Fenix handoff only as a separate source/build-script change with ARM64-only validation.


## Hosted ARM64 runner interruption response — 2026-12-05

Run #29 (GitHub Actions run `47546861904`, source commit `c1bf51003ea52094c64ed42b016072fefbc4b3d4`) failed after approximately 2h. GitHub annotated the job: "The hosted runner lost communication with the server." The main step remained reported as in progress, post-failure artifact steps did not execute, and job-log retrieval returned `BlobNotFound`. The only available build-step log excerpt ended with `Terminated` while Gecko native compilation/linking was active. Rust had completed an optimized build. No compiler diagnostic, explicit OOM message, or container exit status was available. This is evidence of runner/process interruption, not proof of OOM.

The workflow was restructured into distinct GitHub Actions steps while retaining one persistent container and one shared workspace. This exposes separate source acquisition, prebuild, compilation/signing, and APK verification boundaries without transferring the large Gecko tree between fresh hosted runners.

Runner resource headroom is now deliberately larger: Docker is limited to 3 CPUs, 12 GiB RAM, and 14 GiB combined RAM+swap on the standard 4-vCPU/16-GiB runner. This is a controlled mitigation for possible host starvation, not a confirmed root-cause fix. If the container reaches its own memory limit, the host should retain more capacity to report the failure and upload diagnostics.

The dependency cache now targets the actual inherited locations from `scripts/env_common.sh`: `build/.gradle`, `build/gradle/cache`, `build/.cargo/registry`, and `build/.cargo/git`. The previous `build/home/.gradle` path was not the configured Gradle user home. No source trees, Gecko object directories, Maven-local outputs, credentials, or signing files are cached.

Failure diagnostics include the build-step log, host memory/disk snapshots, Docker stats, and final container state including `OOMKilled`, exit code, configured memory, and CPU quota. A hosted-runner communication loss may still prevent later steps and artifact upload; this workflow change improves stage visibility and host headroom but cannot guarantee recovery from total VM loss.


### Confirmed ARM64 CI memory failure and correction — 2026-12-06

Run #31's retained diagnostic artifact proves that the earlier `libxul.so` linker failure was caused by a container OOM. The standard GitHub runner exposes 15.6 GiB host RAM; Gecko auto-selected four jobs from that host figure, while the build container had a 12 GiB memory limit. The container stayed at 100% of that limit through the link and Docker recorded `OOMKilled=true`. Host telemetry also showed swap pressure. The `basic_ios::clear` elfhack message is therefore treated as a consequence of the killed link process, not as proof of a standalone LLVM/LLD bug.

The current correction is `mk_add_options MOZ_PARALLEL_BUILD=2` in `configs/mozconfigs/build.mozconfig`, using Mozilla's documented mozconfig parallelism setting. This reduces concurrent build work without changing full LTO, `-O3`, Rust optimization, hardening, stripping, or the single-ABI release target. Validation is pending the next run.