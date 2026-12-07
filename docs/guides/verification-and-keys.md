# Verification, Checksums & Post-Quantum Release Keys

Every official OmniVault binary is distributed with verifiable integrity artifacts so you never have to trust a download page blindly.

---

## 1. Standard Verification (All Components)

After downloading any component release (`signer-v*`, `companion-v*`, `desktop-v*`, or `mcp-safe-browser-v*`):

### Step 1: Verify `SHA256SUMS`
```bash
sha256sum -c SHA256SUMS --ignore-missing
```
On macOS (if `sha256sum` is absent):
```bash
shasum -a 256 -c SHA256SUMS
```
On Windows PowerShell:
```powershell
Get-FileHash .\<downloaded-file> -Algorithm SHA256
```

### Step 2: Verify GitHub Build-Provenance Attestation (Sigstore)
Where build provenance is published alongside the release (`gh >= 2.49`):
```bash
gh attestation verify <downloaded-file> -R EchoBackVault/OmniVault-Releases
```
This cryptographically confirms the artifact was built from the official workflow and source commit rather than uploaded manually or modified in transit.

---

## 2. Android APK Verification (Signer & Companion)

Android releases include `release-manifest.json` containing the parsed package ID, version code, allowlisted permissions, supported ABIs (`arm64-v8a`, `x86_64`), and signing certificate SHA-256.

### Check with `apksigner` (Desktop)
```bash
apksigner verify --verbose --print-certs omnivault-signer-preview-X.Y.Z.apk
```
Verify that:
- **APK Signature Scheme v3** is **true** and **v1 scheme** is **false** (legacy v1 JAR signatures are never used, preventing ZIP-append tampering).
- Exactly **one** signer certificate is present, matching the pinned SHA-256 fingerprint in [README.md](../../README.md#pinned-signing-fingerprints--verification) and an independent external channel.

### Check on Phone with AppVerifier
1. Install [AppVerifier](https://github.com/soupslurpr/AppVerifier).
2. Add the package ID (`org.omnivault.signer.preview`) and the published certificate SHA-256.
3. Confirm the installed APK matches **before** creating any recovery seed, and re-verify after every update.

---

## 3. Triple-Anchor Post-Quantum Release Verification (Production Roadmap)

Classical signatures alone remain vulnerable to future quantum computers. For OmniVault's production release channel, every release manifest and offline update QR is designed to require **all three** independent signature families simultaneously (**AND** verification—never "any one"):

| Anchor | Algorithm | Role |
| :--- | :--- | :--- |
| **Classical** | `Ed25519` | Compatibility with hardware & Sigstore toolchains |
| **Lattice Post-Quantum** | `ML-DSA-87` *(NIST FIPS 204, Level 5)* | Post-quantum lattice authentication |
| **Hash-Based Post-Quantum** | `SLH-DSA` *(NIST FIPS 205)* | Stateless hash-based root & release anchor (survives even a future break of both curves and lattices) |

> **Current Status:** Preview releases (`omnivault-signer-preview-*`, etc.) use classical APK v3 signing, `SHA256SUMS`, and GitHub Sigstore build provenance (`release-manifest.json` explicitly reports preview status). Production builds fail closed unless all three post-quantum anchors are present and verified against out-of-band pinned public keys.
