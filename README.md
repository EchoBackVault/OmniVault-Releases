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
| **Where risky web code runs** | Inside your local browser or shared vendor containers | **Random disposable cloud sandboxes**—zero banking cookies or downloads saved locally, and the best way to **block Meta, Facebook, Google, and ad networks** from tracking you via pixel tracking or advertiser IDs |
| **Prompt-injection defense** | AI heuristics or prompt rules | **Deterministic policy enforcement outside the model**—domain allowlists and action gating |
| **Confidentiality of numbers & files** | Raw bank statements and screenshots sent to the AI | **Derived Views & Zero-Knowledge Vault**—sensitive calculations run outside the AI; raw records stay encrypted |
| **Post-quantum protection** | Classical cryptography only | **Hybrid Post-Quantum Cryptography** (NIST-standardized `ML-KEM`, `ML-DSA`, `SLH-DSA` paired with classical algorithms) against *Harvest Now, Decrypt Later* |
| **Out-of-band approvals & kill switch** | In-browser popups or chat confirmations | **Dedicated mobile approvals** + **sub-5-second Biometric Hard Power Off** that wipes active cloud sessions |
| **TOTP / 2FA security** | Network-connected apps with cloud sync, clipboard leaks & legacy SHA-1 | **Zero-`INTERNET` Offline Signer**—hardware-backed biometric lock, **SHA-256 & SHA-512** (plus legacy SHA-1) up to **8-digit codes**, and **post-quantum** app-specific transaction approval codes |

---

## Downloads & Component Release Structure

Multiple OmniVault components share this single public release repository. Individual releases may ship a single component or a subset of components as updates become ready.

Each component uses a dedicated tag prefix and strict asset naming so automated updaters never collide:

| Component | Purpose | Tag Pattern | Release Assets | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **OmniVault Signer** *(Android, Beta)* | Zero-`INTERNET` offline TOTP vault & hardware-backed signer | `signer-vX.Y.Z` | `omnivault-signer-X.Y.Z-beta.apk`, `SHA256SUMS`, `release-manifest.json` | [Install & Verify](./docs/guides/signer-install-verify.md) · [User Guide](./docs/guides/signer-user-guide.md) |
| **OmniVault Companion** *(Preview)* | Online mobile push-approval & Hard Power Off app | `companion-vX.Y.Z` | `omnivault-companion-preview-X.Y.Z.apk`, `SHA256SUMS`, `release-manifest.json` | [Companion Guide](./docs/guides/companion-guide.md) |
| **OmniVault Desktop** | Thin desktop client (no local browser engine) | `desktop-vX.Y.Z` | `omnivault-desktop-X.Y.Z-windows-x64.msi`, `.dmg`, `.AppImage`/`.deb`, `SHA256SUMS` | [Desktop Install](./docs/guides/desktop-install.md) |
| **MCP Safe Browser** | Prompt-injection-resistant MCP browser CLI for coding agents | `mcp-safe-browser-vX.Y.Z` | CLI tarballs / zips, `SHA256SUMS` | [Developers & MCP](./docs/use-cases/developers-mcp.md) |

👉 **Browse all downloads on the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases).**

### Important Notes for Updaters & Obtainium Users

- **No single repo-wide "Latest" release:** Because multiple components share this repository, `/releases/latest` only points to whichever non-prerelease component happened to publish most recently. Always pick the release matching the component tag prefix you want (e.g., `signer-v*`, `desktop-v*`, `mcp-safe-browser-v*`).
- **Signer releases:** Signer releases are regular (non-pre-release) GitHub releases, but are never marked repo-wide "Latest". The Companion remains a **Pre-release** preview.
  - `OmniVault Signer` uses package ID `org.omnivault.signer` and its own production signing key.
  - **Production distribution:** Production releases of OmniVault Signer will also be available via **Accrescent** (an Android app store built specifically for high-security app installations) and **Google Play Store**.
- **Obtainium setup (Android Signer / Companion):** Because Desktop or CLI releases in this repository can sit above the newest mobile APK release:
  1. Add repository URL: `https://github.com/EchoBackVault/OmniVault-Releases`
  2. Enable **Include pre-releases** (needed for Companion preview builds; harmless for Signer).
  3. Set **Filter APKs by regular expression**:
     - Signer: `^omnivault-signer-[0-9].*\.apk$`
     - Companion Preview: `^omnivault-companion-preview-.*\.apk$`
  4. Enable **"Fallback to older releases"** in Obtainium so newer Desktop/CLI releases do not block APK update detection.
  5. On Obtainium's main **Apps** screen, **pull down to refresh** so new release info is fetched properly.
  6. Always re-verify the installed APK fingerprint in **AppVerifier** after every install or update.

---

## Pinned Signing Fingerprints & Verification

Every release includes `SHA256SUMS` (and GitHub Sigstore build-provenance attestations when built via CI workflows).

> **Status:** `OmniVault Signer` is in its initial **Beta** release line (`org.omnivault.signer`). Mirror and cross-check the pinned certificate fingerprint below outside GitHub before creating any recovery seed.

| Channel | Package ID | Signing Certificate SHA-256 | Status |
| :--- | :--- | :--- | :--- |
| **OmniVault Signer** | `org.omnivault.signer` | `69:50:47:34:EB:7C:14:C2:A2:F8:64:C8:64:10:CE:0F:5F:CF:B2:F2:4A:8A:6F:A0:C8:47:C6:3B:49:8C:E8:F8` | **Beta** (`signer-v*`, regular releases) |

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
