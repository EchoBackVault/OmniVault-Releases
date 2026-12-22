# AGENTS.md — OmniVault Public Releases Repository

> Canonical guidelines for contributors and AI coding agents working in `EchoBackVault/OmniVault-Releases`.

## 1. Repository Purpose & Strict Confidentiality Boundary

This repository is a **public distribution, release-verification, and user-documentation hub only**.
All application source code, internal engineering specifications, design documents, and build pipelines live privately outside this repository.

**NEVER commit or reference any of the following in this repository:**
1. **Source code or build/signing files:** No `.rs`, `.kt`, `.kts`, `.swift`, `.ts`, `.js`, `Cargo.toml`, `package.json`, Gradle files, or build/signing helper scripts.
2. **Release binaries, archives, or keys:** No `.apk`, `.aab`, `.msi`, `.dmg`, `.AppImage`, `.deb`, `.tar.gz`, `.zip`, `.jks`, `.keystore`, `.p12`, `.pem`, `.key`, `SHA256SUMS`, or `release-manifest.json` committed to git (binaries/manifests belong only on GitHub Releases).
3. **Confidential architecture or internal details:**
   - No internal specifications, proposals, pricing/unit-economics models, roadmaps, or milestone/review records.
   - No internal repository names, internal file paths, internal crate/module names, or private endpoints.
   - No exact internal cryptographic wiring/constructions, key-derivation parameters, internal OS/Android hardening constants or API flags, internal timeouts/thresholds, or cloud-provider/hardware shape blueprints that would help copy or reproduce the sandbox or apps.
4. **Secrets or credentials:** Never commit passwords, tokens, base64 keystores, or private PGP keys.

**What belongs here:**
- Compelling, accurate **user-facing** product benefits, use cases (`docs/use-cases/`), install/verification guides (`docs/guides/`), `README.md`, and `SECURITY.md`.
- Public release-verification and repo-hygiene workflows (`.github/workflows/`) and issue/PR templates (`.github/`).

---

## 2. Multi-Component Release Conventions

Four components share this public repository. A release may ship one component or a subset of components:

| Component | Tag Pattern | Expected Assets | Release Flags |
| :--- | :--- | :--- | :--- |
| **Signer** *(regular release)* | `signer-vX.Y.Z` | `omnivault-signer-X.Y.Z.apk` (package `org.omnivault.signer`), `SHA256SUMS`, `release-manifest.json` | `--latest=false` (no `--prerelease`) |
| **Companion** *(preview)* | `companion-vX.Y.Z` | `omnivault-companion-preview-X.Y.Z.apk`, `SHA256SUMS`, `release-manifest.json` | `--prerelease`, `--latest=false` |
| **Desktop** | `desktop-vX.Y.Z` | `omnivault-desktop-X.Y.Z-*` (`.msi`, `.dmg`, `.AppImage`/`.deb`, signed `.rpm`), `install.sh`, `omnivault-rpm-signing-key.asc`, `SHA256SUMS`, `SHA256SUMS.asc`, `release-manifest.json` | `--latest=false` |
| **MCP Safe Browser** | `mcp-safe-browser-vX.Y.Z` | `omnivault-mcp-safe-browser-X.Y.Z-*` (`.tar.gz`, `.tar.xz`, `.zip`), `SHA256SUMS` | `--latest=false` |

### Rules for Every Release & Doc Update
- **Immutable Releases — upload ALL assets while still a draft:** This repository has **GitHub Immutable Releases** enabled (`422 Cannot upload assets to an immutable release` after publishing). Always create the release with `--draft`, upload **every** required file (including `release-manifest.json` for Signer/Companion, and `install.sh`, `omnivault-rpm-signing-key.asc`, and detached `SHA256SUMS.asc` signed with key `3E3940DC8AB21E3E` for Desktop), confirm every file listed in `SHA256SUMS` is attached, and **only then** publish (`draft=false`).
- **Never overwrite repo-wide "Latest":** Always pass `--latest=false` (and `--prerelease` for preview builds) so one component does not hijack `/releases/latest` for other components.
- **Keep Obtainium guidance accurate:** Remind Android users to set the APK regex filter (`^omnivault-signer-[0-9].*\.apk$`), enable **Include pre-releases**, enable **Fallback to older releases**, and re-verify in **AppVerifier** after every install/update.
- **Release notes hygiene:** Never paste internal build-repo paths, private commit links, or false attestation claims (e.g., do not instruct `gh attestation verify` on locally built releases that have no CI provenance attestation).
- **Never reuse a published tag:** Always increment to the next patch version (`X.Y.(Z+1)`).

---

## 3. Pre-Commit Verification

Before pushing any change to `main`:
1. Confirm `git status` has no binaries, keystores, or private files.
2. Verify all relative Markdown links resolve and `.github/workflows/repo-hygiene.yml` passes.
3. Review `git diff` to ensure zero internal implementation details or confidential information were introduced.
