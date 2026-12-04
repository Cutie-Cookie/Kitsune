# Standing project rules

These rules apply to all future Kitsune work, not only the initial rebrand.

## Project and engineering

1. **Preserve the engine.** Kitsune is based on Firefox/Gecko and GeckoView. Never propose building a browser engine from scratch or replacing the engine as a shortcut.
2. **Preserve upstream hardening.** Understand the reason for each inherited security/privacy patch before changing or removing it. Document any behavior change and its security/compatibility trade-off.
3. **Track pinned sources.** Respect the exact source revisions in `scripts/versions.sh`. Never assume a GitHub mirror is newer than the canonical source without checking. Record the source revision used for each material change.
4. **Keep changes focused.** Prefer existing overlays for added/replaced files, small patches for source edits, and avoid broad automated replacements. Keep the patch registry (`scripts/patches.yaml`) in sync.
5. **Keep public and internal identity separate.** Use Kitsune for public branding and the chosen app IDs for Android installation identity. Do not rename inherited internal variables, namespaces, preference keys, paths, and patch filenames without a complete plan and compatibility review.
6. **Treat package IDs as permanent.** Check all Gradle IDs, manifest values, channel suffixes, updater keys, signing configuration, and distribution metadata together. Once public releases exist, package-ID changes require an explicit migration plan.
7. **No upstream updater leakage.** Never ship a Kitsune build that silently checks IronFox update infrastructure. Keep the updater disabled until a first-party, signed, tested update service exists.
8. **Audit services before switching them.** Do not replace third-party or upstream service URLs blindly. Document ownership, purpose, data flow, privacy implications, fallback, and licensing.
9. **Preserve attribution and licensing.** Retain upstream copyright notices, license headers, required notices, and third-party attributions.
10. **Do not put secrets in Git.** Never commit keystores, private keys, signing passwords, API tokens, access tokens, account data, private messages, or other credentials.

## Builds and validation

11. **No unrequested APK build.** Do not build, sign, publish, or upload an APK unless explicitly requested.
12. **Report tests honestly.** Never claim a patch applied, a build succeeded, or a test passed unless that exact check was run and its result observed. Separate static inspection from executed validation.
13. **Validate high-risk changes.** Package IDs, updater behavior, signing, manifests, Gecko configuration, and patch application require targeted checks before release.
14. **Protect source state.** Check branch names and current commit SHAs before writing. Use expected-head checks when updating refs. Do not force-push or rewrite source history without an explicit reason and approval.
15. **Keep build artifacts out of source control.** Do not commit `external/`, caches, build outputs, APK/AAB/AAR files, logs with private data, or generated secrets.

## Documentation and continuity

16. **Read the project notebook first.** Start each project session by reading `KITSUNE/README.md` and `KITSUNE/RULES.md`, then consult the relevant architecture/decision notes.
17. **Document every work session.** Update `WORK_LOG.md` with date, branch, exact commit hashes, inspected and modified paths, reasons, validation performed, results, and any risks. Record decisions in `DECISIONS.md`, changed paths in `FILE_MAP.md`, tests in `TESTING.md`, and new planned tasks in `ROADMAP.md`.
18. **Record enough detail to resume.** Write durable technical context and exact repository paths/SHAs so another session can continue without relying on chat history.
19. **Do not record private personal information.** Project notes must contain only relevant technical/product facts. Never copy personal details, credentials, private conversation, or unrelated user information into commits or documentation.
20. **Keep the planning branch useful.** The `kitsune/plan` branch is the source of truth for project plans, decisions, notes, history, and general rules. Update it after material changes to `dev`.

## Collaboration

21. Work directly when a request is clear; do not create unnecessary confirmation loops.
22. If a real blocker exists, state exactly what is blocked and what evidence is missing. Do not disguise uncertainty as success.
23. Prefer a complete best-effort result over a promise to finish later. Do not claim background work will happen.