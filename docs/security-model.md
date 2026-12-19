# Security Model

## Current Scaffold

This project currently configures each tool at the user scope. It does not require admin privileges for the default path.

The installer creates:

- `~/.agents/ucsd/` for shared agent guidance, logs, and wrappers.
- `~/.tritonai-harness/codex/skills/` for bundled secure skills plus public/community/user skills installed through other trusted flows.
- `~/.agents/ucsd/runtime/` for a user-scoped Node.js/npm runtime and packaged managed tools.
- Codex home under `~/.tritonai-harness/codex`.
- TritonAI Harness provider settings under `~/.tritonai-harness/userdata/settings.json`.
- User environment variables for the API key, Codex home, TritonAI Harness home, and UCSD endpoint.

## Guardrails

The first-pass guardrails are config-level and file-level:

- Route model traffic through UCSD/TritonAI rather than arbitrary default providers.
- Pin packaged tools to explicit reviewed versions.
- Use npm's `--before` cutoff while staging tool payloads so transitive dependency resolution excludes packages published after the policy date.
- Keep the cutoff synchronized in `.npmrc` and `npm-policy.ts`. The 2026-12-18 advancement admits the pinned Codex CLI 0.179.0 release and its platform payloads while the lockfile, registry signatures, and zero-high `npm audit` remain release gates.
- Pin the TypeScript toolchain exactly, verify registry signatures and attestations after dependency changes, and advance the cutoff only after reviewing newly admitted packages.
- Keep shared instructions in `~/.agents/ucsd/AGENTS.md`.
- Create `~/.agents/ucsd/logs/` as the stable local log destination.
- Write redacted installer transcripts and support reports under `~/.agents/ucsd/logs/` so users can copy a report or reveal the logs folder when setup pauses.
- Add deny/read guidance for common secret files.
- Stage reviewed secure skill folders from the private secure repository at build time. Public AI Team and Community skills are not bundled into the Installer.
- Record Installer-owned secure skill names in `.tritonai-managed-skills.json`; upgrades replace/remove only those names and reject collisions with unowned skill folders.
- Accept managed plugin code only through the canonical `dbalders/TritonAI-Plugins` repository named by the published Harness proof. Harness owns reviewed stable/nightly source pins and plugin selection. Installer pins the published Harness version and verifies proof schema, provenance, safe file paths, and final-artifact size/SHA-512 binding alongside its platform trust policy. Missing or mismatched proof fails closed; Installer never composes or imports plugin code. Production composition remains globally stable and required.
- Require the bundled Harness release to attest that exact plugin composition and bind the attestation to the exact DMG/EXE bytes. Raw plugin directories are never copied separately into the installed machine; Harness permits only the reviewed factories compiled into its signed build and has no runtime discovery or unreviewed package-loading path.
- On macOS, trust the configured Harness release source only for selecting bytes, not for selecting the publisher. Before vendoring and again before activating the staged app, require Apple's code-signing chain, Team ID `DTZW32QN7F` or `G789749RTK` (UC San Diego, which takes over Harness signing), signing identifier `edu.ucsd.tritonai.harness`, and a matching sealed `CFBundleIdentifier`. The requirement intentionally pins no leaf certificate fingerprint, so routine Developer ID certificate renewal under a listed Team ID and the same bundle identifier remains valid.
- On Windows, bind every packaged Harness payload to an explicit, immutable `authenticode` or `unsigned` trust policy. Both modes require the exact release version, filename, size, SHA-512, and plugin-composition proof. The current unsigned release lane skips only publisher checks, warns the operator and user, and may trigger SmartScreen. Once UCSD signing exists, the signed lane additionally requires native Authenticode verification against publisher `The Regents of the University of California`, a signer certificate, and a trusted timestamp before vendoring, before NSIS execution, and on the installed Harness executable. Missing or mismatched policies fail closed; ambient runtime environment variables cannot downgrade a signed package.
- Leave plugin enablement, scoped credentials, managed plugin skills, retirement, and crash recovery to the Harness registry that consumes the statically composed catalog. Full Installer runs replace the owned Harness app and production settings as described below; the settings replacement does not reset conversations, databases, or other plugin state.
- Validate the versioned vendor manifest, skill names, directories, and required `SKILL.md` files before mutating an existing install, and stage the complete replacement set before activation.
- Route TritonAI Harness through Codex by setting the provider instance to `codex`, passing `UCSD_AI_BASE_URL` and `TRITONAI_API_KEY`, exposing TritonAI-routed Codex models, defaulting to `api-glm-5.3`, and disabling stale non-Codex provider entries.
- Manage only the production Harness settings at `~/.tritonai-harness/userdata/settings.json`. Current Harness and its upstream select `dev/settings.json` only when a development server URL is configured, so the production Installer does not create, replace, back up, or patch that developer-owned file.
- Treat every newly written managed settings or recovery file as installing-user-only. On POSIX, every staged, replacement, rollback, and newly written backup file is normalized and verified as mode `0600` before content is written. macOS extended ACL grants are removed and verified absent; on Linux, the `0600` group-class mask leaves POSIX ACL named entries with no effective access without requiring optional system packages. On Windows, each empty staged file is owned by the installing user and receives a protected, non-inheriting DACL containing exactly one explicit allow rule granting that SID full control before content is written; the owner and DACL are verified again after publication. The full Installer's unchanged, moved original is the backup exception described below.
- On a full Installer run, move the existing production settings file unchanged to a unique adjacent `settings.json.backup-<timestamp>-<uuid>` and create fresh configuration from this Installer. The old file is not read, parsed, or required to have the current user's ownership; its original permissions remain on the backup. Reject redirected managed directories and non-regular settings paths. Stage and verify the private replacement before moving the original, publish without overwriting a concurrently created file, and attempt exclusive restoration on failure. Keep prior backups across retries. A process interruption between backup and publication leaves the original in its named backup for recovery.
- The generated defaults patcher and merge writer still require verified existing ownership and preserve JSON preflight, unknown fields, concurrent-edit detection, same-directory atomic replacement, recovery backup, multi-path rollback, and rollback-race protections. Every newly written settings file must pass user-only access verification, including during full installation.
- Avoid relying on Homebrew, system Node, global machine package state, or a live Node.js download during packaged setup. Release preparation requires the official Node checksum and archive to match a repository-reviewed per-platform SHA-256, then binds the filename, size, version, target, and digest in the packaged manifest; runtime installation re-verifies that manifest and archive before a transactional directory swap.
- Treat native launchability as part of artifact identity. Stable macOS packaging boots the final mounted candidate. Unsigned Windows packaging records hashes and validates PE structure on macOS/Wine or Windows, while the separate native-Windows verifier re-hashes and boots the exact portable and Setup candidates before writing runtime proof. The combined signed release contract rejects boot proofs whose SHA-256, version, platform, architecture, packaged flag, or health duration does not match.

## macOS Harness publisher rotation

Routine Developer ID certificate renewal needs no Installer change when the Team ID and bundle identifier remain the same. A proposed Team ID or bundle identifier change is a security-contract change: review the new public identifier and Apple signing evidence, update the pinned constants and positive/negative tests in one PR, and validate a signed Harness artifact before accepting it.

The one approved multi-team period is Harness's move from `DTZW32QN7F` to UC San Diego's `G789749RTK`. Both teams are accepted while Harness ships bridge releases signed by `DTZW32QN7F` and then releases signed by `G789749RTK`, so an Installer may vendor or find either. Remove `DTZW32QN7F` in a later reviewed change once Harness no longer signs with it. Do not accept any other additional publisher. Roll back a mistaken rotation by reverting that identifier change and rebuilding the Installer; never bypass the native requirement.

## Permissions

Default install should not need elevation. Elevation is only expected for:

- Machine-wide managed settings.
- Installing system package managers.
- Writing under `/Library/Application Support`, `/etc`, or `C:\ProgramData`.
- Installing signed desktop apps into machine-level application folders.
- Adding system-wide PATH entries rather than user PATH/profile entries.

For the first version, the app should leave OS prompts to the underlying installer or tool unless UCSD chooses a managed enterprise mode.

## Production Hardening

Before broad distribution:

- Replace long-lived env keys with OS keychain storage or short-lived UCSD gateway tokens where possible.
- Add endpoint allowlisting.
- Add signed update delivery.
- Add a UCSD-maintained package mirror or pre-vetted tarball cache for remaining development fallbacks that still use live npm resolution.
- Keep the pinned Electron/Electron Builder toolchain inside the package-age, registry-signature, attestation, and zero-high-vulnerability gates when advancing it.
- Make telemetry/log upload opt-in or UCSD-policy-driven, with clear redaction rules.
- Move remaining development-only live-download fallbacks behind a UCSD-maintained, pre-vetted artifact mirror.
