<h1 align="center">OmniVault Releases</h1>

<p align="center">
  <b>Private, verifiable AI browsing and hardware-rooted security—without trusting the AI model, leaking your files, or surrendering your devices.</b>
</p>

<p align="center">
  <a href="https://github.com/EchoBackVault/OmniVault-Releases/actions/workflows/repo-hygiene.yml"><img src="https://github.com/EchoBackVault/OmniVault-Releases/actions/workflows/repo-hygiene.yml/badge.svg" alt="Repo Hygiene"></a>
  <a href="https://github.com/EchoBackVault/OmniVault-Releases/releases/tag/signer-v0.4.5"><img src="https://img.shields.io/badge/Android%20Signer-v0.4.5-3DDC84?logo=android&logoColor=white" alt="Android Signer v0.4.5"></a>
  <a href="https://github.com/EchoBackVault/OmniVault-Releases/releases/tag/desktop-v0.1.7"><img src="https://img.shields.io/badge/Desktop-v0.1.7%20Linux-0A7EA4?logo=linux&logoColor=white" alt="Desktop v0.1.7"></a>
  <img src="https://img.shields.io/badge/Signer-Zero--INTERNET-0A7EA4" alt="Zero-INTERNET Signer">
  <img src="https://img.shields.io/badge/Crypto-Hybrid%20Post--Quantum-6E40C9" alt="Hybrid Post-Quantum">
</p>

<p align="center">
  <a href="https://github.com/EchoBackVault/OmniVault-Releases/releases/download/signer-v0.4.5/omnivault-signer-0.4.5.apk"><img src="https://img.shields.io/badge/Download-Signer%20APK%20(Android)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download OmniVault Signer APK"></a>
  <a href="https://github.com/EchoBackVault/OmniVault-Releases/releases/download/desktop-v0.1.7/omnivault-desktop-0.1.7-linux-amd64.deb"><img src="https://img.shields.io/badge/Download-Desktop%20(.deb%20Ubuntu)-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Download OmniVault Desktop .deb"></a>
  <a href="https://github.com/EchoBackVault/OmniVault-Releases/releases/download/desktop-v0.1.7/omnivault-desktop-0.1.7-1.x86_64.rpm"><img src="https://img.shields.io/badge/Download-Desktop%20(.rpm%20Fedora)-51A2DA?style=for-the-badge&logo=fedora&logoColor=white" alt="Download OmniVault Desktop .rpm"></a>
</p>

OmniVault runs untrusted web sessions and autonomous tasks inside isolated, hardware-attested cloud or local sandboxes with security enforcement written outside the AI model. Banking cookies, sensitive PDFs, and risky links never touch your laptop's disk—while every payment, external send, or confidential document release requires a hardware-verified tap on your phone.

> **This repository is the official public distribution and user documentation hub for OmniVault releases.** Source code and internal engineering details are maintained privately.
>
> **Status — Active Production Release (`org.omnivault.signer`):** `signer-v*` releases are regular production releases of **OmniVault Signer**. We are actively refining the app—expect frequent bug fixes, improvements, and occasional breaking UX changes. Keep your 24-word recovery seed and encrypted backup safe, and re-verify the pinned certificate after every update.

---

## Why OmniVault Is Different

Most centralized AI agent platforms (such as **Meta Muse**, **Claude Duet**, **OpenAI Codex/Dots**, or **Google Gemini**) rely on cloud app connectors and third-party MCP servers holding long-lived **OAuth tokens**—creating a centralized platform-breach blast radius while locking out banks, government portals, and healthcare systems that do not offer MCP or OAuth APIs. Consumer browser extensions, meanwhile, ask you to hand your real login cookies and local filesystem to the AI model itself.

OmniVault is engineered around **"Your Own Cloud Laptop"** and **zero implicit trust**:

| Capability | Centralized AI Platforms & Local Agents | **OmniVault** |
| :--- | :--- | :--- |
| **Access model (Zero-OAuth-Token)** | Cloud app connectors & third-party MCP servers holding persistent OAuth tokens—single breach blast radius; excludes banks, govt & healthcare portals without OAuth/MCP | **"Your Own Cloud Laptop"**—isolated, disposable cloud sandboxes with **zero stored platform OAuth tokens**; works natively with any web portal (banking, government, healthcare) |
| **Pre-task web verification** | Launches straight into broken, spoofed, or degraded pages | **Pre-Task Website Health, Integrity & Latency Gate**—verifies target site availability, TLS/transport integrity, and response latency before any credentials or actions are attempted |
| **Where risky web code runs** | Inside your local browser or shared vendor containers | **Disposable isolated cloud sandboxes**—zero banking cookies or downloads saved locally, blocking ad-network pixel tracking and cross-site advertiser IDs |
| **Prompt-injection defense** | AI heuristics or prompt rules | **Deterministic policy enforcement outside the model**—domain allowlists and action gating |
| **Confidentiality of numbers & files** | Raw bank statements and screenshots sent to the AI | **Derived Views & Zero-Knowledge Vault**—sensitive calculations run outside the AI; raw records stay encrypted |
| **Post-quantum protection** | Classical cryptography only | **Hybrid Post-Quantum Cryptography** (NIST-standardized `ML-KEM`, `ML-DSA`, `SLH-DSA` paired with classical algorithms) against *Harvest Now, Decrypt Later* |
| **Out-of-band approvals & kill switch** | In-browser popups or chat confirmations | **Dedicated mobile WYSIWYS approvals** + **sub-5-second Biometric Hard Power Off** that wipes active cloud sessions |
| **Authenticator / 2FA & Tx Signer** | Network-connected apps with cloud sync, clipboard leaks & legacy SHA-1 | **Zero-`INTERNET` Offline Signer**—**Authenticator app / 2FA codes** (Google Authenticator / Microsoft Authenticator / Authy compatible; **RFC 6238** `SHA-1`/`SHA-256`/`SHA-512`, 6–8 digits), **RFC 6287 OATH OCRA** for external bank/enterprise portals, and **hybrid post-quantum** OmniVault transaction approvals |

---

## Downloads & Component Release Structure

Multiple OmniVault components share this single public release repository. Individual releases may ship a single component or a subset of components as updates become ready.

Each component uses a dedicated tag prefix and strict asset naming so automated updaters never collide:

| Component | Purpose | Tag Pattern | Release Assets | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **OmniVault Signer** *(Android)* | Zero-`INTERNET` offline 2FA authenticator (RFC 6238), external OCRA signer (RFC 6287) & hardware-backed Tx Signer | `signer-vX.Y.Z` | `omnivault-signer-X.Y.Z.apk`, `SHA256SUMS`, `release-manifest.json` | [Install & Verify](./docs/guides/signer-install-verify.md) · [User Guide](./docs/guides/signer-user-guide.md) |
| **OmniVault Companion** *(Preview)* | Online mobile push-approval & Hard Power Off app | `companion-vX.Y.Z` | `omnivault-companion-preview-X.Y.Z.apk`, `SHA256SUMS`, `release-manifest.json` | [Companion Guide](./docs/guides/companion-guide.md) |
| **OmniVault Desktop** | Thin desktop client with **Home Guard** local security checkup (no local browser engine) | `desktop-vX.Y.Z` | `omnivault-desktop-X.Y.Z-linux-amd64.deb`, `omnivault-desktop-X.Y.Z-1.x86_64.rpm`, `install.sh`, `omnivault-rpm-signing-key.asc`, `SHA256SUMS`, `SHA256SUMS.asc`, `release-manifest.json` | [Desktop Install](./docs/guides/desktop-install.md) |
| **MCP Safe Browser** | Prompt-injection-resistant MCP browser CLI for coding agents | `mcp-safe-browser-vX.Y.Z` | CLI tarballs / zips, `SHA256SUMS` | [Developers & MCP](./docs/use-cases/developers-mcp.md) |

👉 **Browse all downloads on the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases).**

### Important Notes for Updaters & Obtainium Users

- **No single repo-wide "Latest" release:** Because multiple components share this repository, `/releases/latest` only points to whichever non-prerelease component happened to publish most recently. Always pick the release matching the component tag prefix you want (e.g., `signer-v*`, `desktop-v*`, `mcp-safe-browser-v*`).
- **Signer & Desktop releases:** Signer and Desktop releases are regular (non-pre-release) GitHub releases, but are never marked repo-wide "Latest". The Companion remains a **Pre-release** preview.
  - `OmniVault Signer` uses package ID `org.omnivault.signer` and its own production signing key. Earlier `0.3.x-beta` installs (`org.omnivault.signer`) upgrade cleanly in place without losing your vault.
  - **App store distribution:** OmniVault Signer is also planned for **Accrescent** (an Android app store built specifically for high-security app installations) and **Google Play Store**.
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

> **Status:** `OmniVault Signer` (`org.omnivault.signer`) and `OmniVault Desktop` (`org.omnivault.desktop`) ship regular production releases with frequent bug fixes and updates. Mirror and cross-check the pinned fingerprints below outside GitHub before creating any recovery seed or installing packages.

| Component | Identifier | Signing Key / Certificate Fingerprint | Status |
| :--- | :--- | :--- | :--- |
| **OmniVault Signer** | `org.omnivault.signer` | Cert SHA-256: `69:50:47:34:EB:7C:14:C2:A2:F8:64:C8:64:10:CE:0F:5F:CF:B2:F2:4A:8A:6F:A0:C8:47:C6:3B:49:8C:E8:F8` | **Regular release** (`signer-v*`) |
| **OmniVault Desktop** *(RPM & `SHA256SUMS.asc`)* | `org.omnivault.desktop` (Key ID `3E3940DC8AB21E3E`) | OpenPGP (Ed25519): `91CD1837AD2E9C8808CCE6DD3E3940DC8AB21E3E` *(expires `2028-12-21`)* | **Regular release** (`desktop-v*`) |

See [Verification & Release Keys](./docs/guides/verification-and-keys.md) for step-by-step verification commands (`sha256sum`, `gpg --verify`, `rpm -K`, `apksigner`, `AppVerifier`, and upcoming post-quantum signatures).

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
- [Hardened OS Recommendations (Immutable Linux, Distrobox & GrapheneOS)](./docs/guides/hardened-os-guide.md) — Defense against malicious no-click exploits for gaming, rootless containers, fast AI computer-use agents (**Meta Muse**, **Claude Duet**, **OpenAI Dot**, **OpenAI Skydive**), and **Google Pixel** / **Motorola Signature 27** phones
- [Security Architecture & Responsible Disclosure](./SECURITY.md)
