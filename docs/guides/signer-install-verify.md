# OmniVault Signer (Android) — Install & Verify

**OmniVault Signer** (`signer-vX.Y.Z`) is a standalone, zero-`INTERNET` Android authenticator and hardware-backed cryptographic signer. Because it protects your 2FA secrets and recovery seed, **always verify the APK integrity and signing certificate fingerprint before creating any recovery seed.**

> **Requirements:** Android 10+, 64-bit ARM (`arm64-v8a`) or `x86_64`, and a strong biometric lock (fingerprint or Class 3 face unlock) enrolled in Android Settings.
>
> **Preview Notice:** Preview builds use package ID `org.omnivault.signer.preview` (*"OmniVault Signer Preview"*) and a preview signing key. They install side by side with future production builds (`org.omnivault.signer`) and never collide. When production ships, migrate cleanly using your 24-word recovery seed and encrypted backup QR.

---

## 1. Download & Verify on a Computer (Recommended)

1. From the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases), open the latest `signer-vX.Y.Z` release and download:
   - `omnivault-signer-preview-X.Y.Z.apk`
   - `SHA256SUMS`
   - `release-manifest.json` *(optional)*
2. Verify the SHA-256 checksum (and Sigstore build-provenance attestation if published for that release):
   ```bash
   sha256sum -c SHA256SUMS
   # If a GitHub build-provenance attestation is published for the release:
   gh attestation verify omnivault-signer-preview-X.Y.Z.apk -R EchoBackVault/OmniVault-Releases
   ```
3. *(Optional, if Android `build-tools` is installed)* Check the APK signing certificate directly:
   ```bash
   apksigner verify --print-certs omnivault-signer-preview-X.Y.Z.apk
   ```
   > **Format note:** `apksigner` prints the certificate SHA-256 in **lowercase without colons** (`a1b2c3...`), whereas release notes display **uppercase with colons** (`A1:B2:C3:...`). Both represent the exact same 64 hex characters. Confirm they match the pinned fingerprint in the [README](../../README.md#pinned-signing-fingerprints--verification), release notes, and `release-manifest.json`.

---

## 2. Install Methods

### Method A: `adb install` (Best — Required for Air-Gapped Phones)
Installing over USB via `adb` avoids placing the APK in Android's shared `/sdcard/Download/` folder:
1. Temporarily enable **Developer options → USB debugging** on the phone.
2. Run:
   ```bash
   adb install omnivault-signer-preview-X.Y.Z.apk
   ```
3. Turn **USB debugging** back **off** immediately after installing.

### Method B: Obtainium (Connected Phones Only — Never Air-Gapped Phones)
Because multiple OmniVault components (`desktop-v*`, `mcp-safe-browser-v*`, etc.) share this repository, configure Obtainium carefully so Desktop or CLI releases do not hide newer Signer releases:
1. Add App URL: `https://github.com/EchoBackVault/OmniVault-Releases`
2. Enable **Include pre-releases** (for preview releases).
3. Set **Filter APKs by regular expression** to:
   ```regex
   ^omnivault-signer-preview-.*\.apk$
   ```
4. Enable **Fallback to older releases** in Obtainium settings. *(This ensures Obtainium continues scanning past any newer Desktop or CLI releases in the repo feed until it finds the latest `omnivault-signer-preview-*.apk`.)*
5. **When checking for updates:** on Obtainium's main **Apps** screen, **pull down to refresh** so it fetches the latest release details properly.
6. **Always re-verify in AppVerifier** after every install or update.

### Method C: Direct Browser Download on Phone (Least Preferred)
1. First check **Settings → Apps → Special app access → All files access** and confirm no untrusted app has broad storage access.
2. Open the downloaded `.apk`, grant **Install unknown apps** only for that browser/file manager, install, and immediately switch **Install unknown apps** back **off**.

---

## 3. Mandatory Post-Install Verification (Before Creating a Seed)

Before creating your 24-word recovery seed or adding accounts:

1. **Pin & verify the installed APK in AppVerifier:**
   - Install [AppVerifier](https://github.com/soupslurpr/AppVerifier).
   - Add package `org.omnivault.signer.preview` with the signing certificate SHA-256 from the [README](../../README.md#pinned-signing-fingerprints--verification).
   - Confirm AppVerifier reports a **match** after install and after every future update.
2. **Verify Zero Network Permissions:**
   - Long-press the **OmniVault Signer** icon → **App info → Permissions** (and **Mobile data & Wi-Fi**).
   - Confirm there is **no Network / Internet access** and **no Install unknown apps** permission.

---

## 4. Updating Safely

- Install newer APKs directly **over** the existing installation—because the package ID and signing key remain the same, your sealed vault stays intact.
- **If Android ever says the update "conflicts" or the signature does not match: STOP.** Do not uninstall to "fix" it—uninstalling deletes your on-device vault, and a signature mismatch means the APK is not signed by the same key. If you ever must reinstall on a clean device, restore using your 24-word recovery seed and encrypted backup QR.
