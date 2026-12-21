# Security Policy & Threat-Model Overview

OmniVault is built on a single foundational principle: **do not trust the AI model, untrusted web pages, or external networks with unverified authority.** Every consequential boundary is enforced outside the AI and backed by hardware isolation and post-quantum cryptography.

---

## Core Security Guarantees

### 1. Zero-Trust AI Containment
- **The AI model is never trusted with unrestricted authority.** Prompt injections embedded in web pages, emails, PDFs, or third-party integrations cannot grant themselves new network access, extract secrets, or trigger financial/external actions.
- **Strict domain & network controls:** Automated browsing enforces deny-by-default outbound access rules and blocks access to private/local networks.
- **Derived Views protect sensitive numbers:** When reconciling financial statements or structured records, deterministic calculations run outside the AI model—keeping raw financial figures out of AI prompts.

### 2. Hardware-Attested Compute, Zero-OAuth-Token & Zero Local Footprint
- Interactive sessions run in disposable, hardware-isolated sandboxes (Confidential Cloud VMs or local isolated VMs)—acting as **"Your Own Cloud Laptop"** rather than a centralized agent hub holding persistent OAuth tokens across third-party connectors.
- **Pre-Task Website Health, Integrity & Latency Gate:** Before an automated task or sensitive session starts, OmniVault checks the target site's availability, TLS/transport integrity, and response latency to catch broken, degraded, or suspicious endpoints before credentials or actions are attempted.
- **Zero persistent local traces:** Your desktop thin client displays remote sessions and structured views—never storing raw untrusted web content, banking cookies, or risky PDF downloads in `~/Downloads`.
- **Ephemeral by default:** Session cookies, caches, and temporary state are destroyed when a task stops.

### 3. Post-Quantum Cryptography (Hybrid Approach)
To defend against **Harvest Now, Decrypt Later** adversaries, OmniVault uses a **hybrid post-quantum** approach—combining proven classical cryptography with NIST-standardized post-quantum algorithms (`ML-KEM`, `ML-DSA`, and `SLH-DSA`) across transport, zero-knowledge vault storage, out-of-band approvals, and upcoming production release signatures. Even if a weakness is discovered in one mathematical family, the independent second family preserves protection.

### 4. Zero-`INTERNET` Signer & Zero-Telemetry Guarantees
`OmniVault Signer` is engineered to remain unreachable over any network:
- **Zero network permissions:** Verified at build and release time to request **no `INTERNET` permission**, no Bluetooth, no NFC, and no package-install permissions.
- **No telemetry, no analytics, no cloud sync:** Zero crash reporters, ad SDKs, or background network calls exist in the Signer APK.
- **Hardware-backed biometric protection:** Vault keys are protected by hardware-backed strong biometrics only (never downgrading to a device PIN or pattern).
- **Minimized memory & screen exposure:** Only the single 2FA code you tap is briefly revealed, nothing is copied to the clipboard, screenshots and screen recording are blocked, and recovery words are entered via an isolated in-app keyboard so third-party keyboards never observe your seed.

### 5. Out-of-Band Approvals & Rapid Hard Power Off
- Every payment, outbound message, or confidential data release displays a clear **WYSIWYS (What You See Is What You Sign)** summary on your phone screen before execution.
- **Biometric Hard Power Off** terminates active cloud instances in seconds and returns a verifiable shutdown confirmation.

### 6. OS-Level Hardening Against Zero-Click Exploits
For defense-in-depth beyond app isolation, we recommend:
- **Desktop:** Immutable Linux distributions (**Fedora Sway Atomic**, **Bazzite 64-bit**, **SteamOS**) with rootless containers—plus **Distrobox (`ubuntu:latest`)** when wider app support is needed.
- **Mobile:** **GrapheneOS** on supported **Google Pixel** and **Motorola Signature 27** devices for hardened exploit mitigations and strict permission isolation.

See [Hardened OS Recommendations](./docs/guides/hardened-os-guide.md) for details.

---

## Verifying Releases Before Installing

Never trust a binary without verifying it first:
1. Check `SHA256SUMS` against your downloaded file (`sha256sum -c SHA256SUMS`).
2. Verify GitHub's Sigstore build-provenance attestation when published (`gh attestation verify <asset> -R EchoBackVault/OmniVault-Releases`).
3. For Android APKs, verify APK Signature Scheme v3 (legacy v1 JAR signing is never used) and pin the signing certificate SHA-256 in **AppVerifier** before creating any recovery seed.

Full instructions are in [Verification & Release Keys](./docs/guides/verification-and-keys.md) and [Signer Install & Verification](./docs/guides/signer-install-verify.md).

---

## Reporting a Vulnerability

**Please do NOT open a public GitHub issue for security vulnerabilities.**

If you discover a security issue, cryptographic weakness, permission bypass, or release-integrity problem:
1. Report it privately using GitHub **Private Vulnerability Reporting** on this repository (*Security → Advisories → Report a vulnerability*), or contact the maintainers privately through official channels.
2. Include:
   - Component and version tag (e.g., `signer-v0.1.0`, `desktop-v0.1.0`)
   - Steps to reproduce and impact assessment
   - Any verification output (`release-manifest.json`, `apksigner`, logs with secrets redacted)

### PGP Key for Encrypted Reports
> *Maintainer PGP key fingerprint and public key block will be published here prior to production launch. Until then, use GitHub Private Vulnerability Reporting.*

We aim to acknowledge security reports within **48 hours** and coordinate responsible disclosure before any public advisory.
