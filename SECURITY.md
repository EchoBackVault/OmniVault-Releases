# Security Policy & Threat-Model Overview

OmniVault is built on a single foundational principle: **do not trust the AI model, the browser renderer, or the network with unverified authority.** Every consequential boundary is enforced outside the AI in deterministic, memory-safe Rust and backed by hardware isolation and post-quantum cryptography.

---

## Core Security Guarantees

### 1. Zero-Trust AI Containment
- **The AI model is treated as potentially compromised at all times.** Prompt injections embedded in web pages, emails, PDFs, or third-party tool definitions cannot grant themselves new network access, read raw secrets, or trigger financial/external actions.
- **Strict domain & egress enforcement:** Automated browsing runs through a deny-by-default egress filter with pinned DNS and private-network blocking.
- **Derived Views protect sensitive numbers:** When reconciling financial statements or structured records, deterministic Rust extractors compute totals locally—keeping raw financial figures out of LLM prompts.

### 2. Hardware-Attested Confidential Compute & Zero Local Footprint
- Interactive sessions run in disposable, hardware-isolated sandboxes (Confidential Cloud VMs such as AMD SEV-SNP / Intel TDX, or local micro-VMs).
- **Zero persistent local traces:** Your desktop thin client receives pixels and inert structured views—never raw untrusted DOMs, banking cookies, or risky PDF downloads in `~/Downloads`.
- **Ephemeral by default:** Session cookies, caches, and temporary state are destroyed when a task stops.

### 3. Post-Quantum Cryptography (Hybrid-Only Rule)
To defeat **Harvest Now, Decrypt Later (HNDL)** adversaries, OmniVault enforces a strict **Hybrid-Only** cryptographic posture across transport, vault encryption, and approvals—combining classical battle-tested primitives with NIST-standardized post-quantum algorithms so a break in *either* family alone never breaks confidentiality or authenticity:
- **Transport:** Hybrid TLS (`X25519MLKEM768` / NIST FIPS 203 `ML-KEM`).
- **Zero-Knowledge Vault & Cold QR Backups:** Hybrid `X-Wing` HPKE (`X25519` + `ML-KEM-768`), encrypted so cloud infrastructure cannot decrypt your vault documents.
- **Out-of-Band Approvals:** Hybrid `P-256` hardware key + `ML-DSA-65` (NIST FIPS 204) WYSIWYS signatures.
- **Release Authenticity (Production Roadmap):** Triple-anchor manifest signatures combining three distinct mathematical families—**`Ed25519` (classical) + `ML-DSA-87` (lattice PQ, FIPS 204) + `SLH-DSA` (stateless hash-based PQ, FIPS 205)**—where all three must verify simultaneously.

### 4. Zero-`INTERNET` Signer & Zero-Telemetry Guarantees
`OmniVault Signer` (`A4`) is engineered to be provably unreachable over any network:
- **Zero network permissions:** Built with a strict compile-time and release-time manifest gate. The APK requests **no `INTERNET` permission**, no `ACCESS_NETWORK_STATE`, no Bluetooth, no NFC, and no `REQUEST_INSTALL_PACKAGES`.
- **No telemetry, no analytics, no cloud sync:** No crash reporters, advertising SDKs, or background update checks exist inside the Signer APK.
- **Hardware-bound biometric encryption:** Vault keys are wrapped by Android Keystore / StrongBox (`AES-256-GCM`) using strict `BIOMETRIC_STRONG` authentication only (never downgrading to device PIN or pattern).
- **Single-entry memory isolation & zeroization:** Only the single 6–8 digit TOTP code you tap is decrypted in Rust memory for 15 seconds, then wiped (`zeroize`). Nothing is ever copied to the Android clipboard.
- **Window & input hardening:** `FLAG_SECURE` blocks screenshots and screen recording, overlay attacks are blocked (`HIDE_OVERLAY_WINDOWS` + obscured-touch filtering), and recovery words are entered via an isolated in-app keyboard so third-party IMEs never see your seed.

### 5. Out-of-Band Approvals & `< 5 s` Hard Power Off
- Every payment, outbound message, or confidential data release displays a clear **WYSIWYS (What You See Is What You Sign)** summary on your phone screen before execution.
- **Biometric Hard Power Off** terminates active cloud instances via dual-path revocation and hypervisor power-cut in under 5 seconds, returning a signed `active_vms = 0` receipt.

---

## Verifying Releases Before Installing

Never trust a binary without verifying it first:
1. Check `SHA256SUMS` against your downloaded file (`sha256sum -c SHA256SUMS`).
2. Verify GitHub's Sigstore build-provenance attestation (`gh attestation verify <asset> -R EchoBackVault/OmniVault-Releases`).
3. For Android APKs, verify APK Signature Scheme v3 (legacy v1 JAR signing is strictly forbidden) and pin the signing certificate SHA-256 in **AppVerifier** before creating any recovery seed.

Full instructions are in [Verification & Release Keys](./docs/guides/verification-and-keys.md) and [Signer Install & Verification](./docs/guides/signer-install-verify.md).

---

## Reporting a Vulnerability

**Please do NOT open a public GitHub issue for security vulnerabilities.**

If you discover a security issue, cryptographic weakness, permission bypass, or release-integrity problem:
1. Report it privately using GitHub **Private Vulnerability Reporting** on this repository (*Security → Advisories → Report a vulnerability*) if enabled, or contact the maintainers privately via the security contact listed on the project's official channel.
2. Include:
   - Component and version tag (e.g., `signer-v0.1.0`, `desktop-v0.1.0`)
   - Steps to reproduce and impact assessment
   - Any verification output (`release-manifest.json`, `apksigner`, logs with secrets redacted)

### PGP Key for Encrypted Reports
> *Maintainer PGP key fingerprint and public key block will be published here prior to production launch. Until then, use GitHub Private Vulnerability Reporting.*

We aim to acknowledge security reports within **48 hours** and coordinate responsible disclosure before any public advisory.
