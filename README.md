# OmniVault Releases

**Private, verifiable AI browsing and hardware-rooted security—without trusting the AI model, leaking your files, or surrendering your devices.**

OmniVault runs untrusted web sessions and autonomous tasks inside isolated, hardware-attested cloud or local sandboxes with security enforcement written outside the AI model. Banking cookies, sensitive PDFs, and risky links never touch your laptop's disk—while every payment, external send, or confidential document release requires a hardware-verified tap on your phone.

> **This repository is the official public distribution and user documentation hub for OmniVault releases.** Source code and internal engineering details are maintained privately.
>
> **Status — Initial Release (Beta):** `signer-v*` releases are the initial public releases of OmniVault Signer. Expect frequent updates, bug fixes, and occasional big changes. Keep your 24-word recovery seed and encrypted backup safe, and re-verify the pinned certificate after every update.

---

## Why OmniVault Is Different

Most AI browser agents and consumer security tools ask you to hand your real login cookies, inbox, and local filesystem to an opaque vendor cloud—or rely on the AI model itself to "promise" not to obey prompt injections. OmniVault is engineered from the ground up around **zero implicit trust**:

| Capability | Typical Cloud / Local AI Agents | **OmniVault** |
| :--- | :--- | :--- |
| **Where risky web code runs** | Inside your local browser or shared vendor containers | **Disposable isolated sandboxes**—zero banking cookies or downloads saved to your personal device |
| **Prompt-injection defense** | AI heuristics or prompt rules | **Deterministic policy enforcement outside the model**—domain allowlists and action gating |
| **Confidentiality of numbers & files** | Raw bank statements and screenshots sent to the AI | **Derived Views & Zero-Knowledge Vault**—sensitive calculations run outside the AI; raw records stay encrypted |
| **Post-quantum protection** | Classical cryptography only | **Hybrid Post-Quantum Cryptography** (NIST-standardized `ML-KEM`, `ML-DSA`, `SLH-DSA` paired with classical algorithms) against *Harvest Now, Decrypt Later* |
| **Out-of-band approvals & kill switch** | In-browser popups or chat confirmations | **Dedicated mobile approvals** + **sub-5-second Biometric Hard Power Off** that wipes active cloud sessions |
| **TOTP / 2FA security** | Network-connected apps with cloud sync & clipboard leaks | **Zero-`INTERNET` Offline Signer**—hardware-backed biometric lock, single-code reveal, no clipboard, no network permissions |

---

## Downloads & Component Release Structure

Multiple OmniVault components share this single public release repository. Individual releases may ship a single component or a subset of components as updates become ready.

Each component uses a dedicated tag prefix and strict asset naming so automated updaters never collide:

| Component | Purpose | Tag Pattern | Release Assets | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **OmniVault Signer** *(Android, Beta)* | Zero-`INTERNET` offline TOTP vault & hardware-backed signer | `signer-vX.Y.Z` | `omnivault-signer-preview-X.Y.Z.apk`, `SHA256SUMS`, `release-manifest.json` | [Install & Verify](./docs/guides/signer-install-verify.md) · [User Guide](./docs/guides/signer-user-guide.md) |
| **OmniVault Companion** *(Preview)* | Online mobile push-approval & Hard Power Off app | `companion-vX.Y.Z` | `omnivault-companion-preview-X.Y.Z.apk`, `SHA256SUMS`, `release-manifest.json` | [Companion Guide](./docs/guides/companion-guide.md) |
| **OmniVault Desktop** | Thin desktop client (no local browser engine) | `desktop-vX.Y.Z` | `omnivault-desktop-X.Y.Z-windows-x64.msi`, `.dmg`, `.AppImage`/`.deb`, `SHA256SUMS` | [Desktop Install](./docs/guides/desktop-install.md) |
| **MCP Safe Browser** | Prompt-injection-resistant MCP browser CLI for coding agents | `mcp-safe-browser-vX.Y.Z` | CLI tarballs / zips, `SHA256SUMS` | [Developers & MCP](./docs/use-cases/developers-mcp.md) |

👉 **Browse all downloads on the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases).**

### Important Notes for Updaters & Obtainium Users

- **No single repo-wide "Latest" release:** Because multiple components share this repository, `/releases/latest` only points to whichever non-prerelease component happened to publish most recently. Always pick the release matching the component tag prefix you want (e.g., `signer-v*`, `desktop-v*`, `mcp-safe-browser-v*`).
- **Signer releases:** Signer releases are regular (non-pre-release) GitHub releases, but are never marked repo-wide "Latest". The Companion remains a **Pre-release** preview.
  - `OmniVault Signer` uses package ID `org.omnivault.signer.preview` and a dedicated preview signing key so it installs safely alongside future production builds without conflicts.
- **Obtainium setup (Android Signer / Companion):** Because Desktop or CLI releases in this repository can sit above the newest mobile APK release:
  1. Add repository URL: `https://github.com/EchoBackVault/OmniVault-Releases`
  2. Enable **Include pre-releases** (needed for Companion preview builds; harmless for Signer).
  3. Set **Filter APKs by regular expression**:
     - Signer Preview: `^omnivault-signer-preview-.*\.apk$`
     - Companion Preview: `^omnivault-companion-preview-.*\.apk$`
  4. Enable **"Fallback to older releases"** in Obtainium so newer Desktop/CLI releases do not block APK update detection.
  5. On Obtainium's main **Apps** screen, **pull down to refresh** so new release info is fetched properly.
  6. Always re-verify the installed APK fingerprint in **AppVerifier** after every install or update.

---

## Pinned Signing Fingerprints & Verification

Every release includes `SHA256SUMS` (and GitHub Sigstore build-provenance attestations when built via CI workflows).

> **Status:** `OmniVault Signer` is in its initial **Beta** release line (`org.omnivault.signer.preview`). Mirror and cross-check the pinned certificate fingerprint below outside GitHub before creating any recovery seed.

| Channel | Package ID | Signing Certificate SHA-256 | Status |
| :--- | :--- | :--- | :--- |
| **Signer Preview** | `org.omnivault.signer.preview` | `7E:90:45:A8:20:2D:CD:C8:8F:FB:A7:77:0C:1D:C5:66:4C:53:DD:27:40:95:3C:B6:42:3A:70:64:AC:59:8A:6A` | **Under testing (`signer-v0.1.0`+)** — evaluation only; do not store real high-value production seeds |
| **Signer Production** | `org.omnivault.signer` | *To be published with post-quantum release verification* | Planned |

See [Verification & Release Keys](./docs/guides/verification-and-keys.md) for step-by-step verification commands (`sha256sum`, `gh attestation verify`, `apksigner`, `AppVerifier`, and upcoming post-quantum signatures).

---

## Documentation

### Use Cases
- [Regulated Professionals (CPAs, Attorneys, Advisors)](./docs/use-cases/professionals.md) — Zero local client files, Derived Views, and hardware-attested privacy
- [Travelers & Executives](./docs/use-cases/travel-and-executives.md) — Travel Mode, border/theft protection, and rapid Hard Power Off
- [Households & Elder Care](./docs/use-cases/household-and-elders.md) — Safe Open for suspicious links, subscription/bill audits, and 2-of-2 Co-Approval
- [Developers & AI Coding Agents (MCP Safe Browser)](./docs/use-cases/developers-mcp.md) — Prompt-injection-resistant browser tooling for Claude Code, Cursor, and Codex

### Guides & Security
- [Desktop Client Install & Power Control](./docs/guides/desktop-install.md)
- [Signer Install & Verification (adb / Obtainium / AppVerifier)](./docs/guides/signer-install-verify.md)
- [Signer User Guide (Offline TOTP, Recovery, Backup QR, Pulse-Tap)](./docs/guides/signer-user-guide.md)
- [Companion Guide (WYSIWYS Approvals & Hard Power Off)](./docs/guides/companion-guide.md)
- [Verification, Checksums & Post-Quantum Keys](./docs/guides/verification-and-keys.md)
- [Security Architecture & Responsible Disclosure](./SECURITY.md)
