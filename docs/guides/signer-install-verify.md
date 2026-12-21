# OmniVault Signer (Android) — Install & Verify

**OmniVault Signer** (`signer-vX.Y.Z`) is a standalone, zero-`INTERNET` Android authenticator and hardware-backed cryptographic signer. Because it protects your 2FA secrets and recovery seed, **always verify the APK integrity and signing certificate fingerprint before creating any recovery seed.**

> **Requirements:** Android 10+ (phones, foldables, and tablets), 64-bit ARM (`arm64-v8a`) or `x86_64`, and a strong biometric lock (fingerprint or Class 3 face unlock) enrolled in Android Settings.
>
> **Release Note:** **OmniVault Signer** (`org.omnivault.signer`) ships regular production releases (`omnivault-signer-X.Y.Z.apk`), though you should still expect frequent bug fixes and updates as new capabilities roll out. Existing `0.3.x-beta` installs (`org.omnivault.signer`) upgrade cleanly in place and keep your vault intact. If you used the retired early preview (`org.omnivault.signer.preview`), move your accounts with your 24-word recovery seed and encrypted backup QR, then uninstall the preview only after verifying your restore.
>
> **Mobile Security Tip:** For maximum privacy and protection against malicious no-click exploits, we recommend running **GrapheneOS** on supported **Google Pixel** or **Motorola Signature 27** devices. See the [Hardened OS Guide](./hardened-os-guide.md).

---

## 1. Download & Verify on a Computer (Recommended)

1. From the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases), open the latest `signer-vX.Y.Z` release and download:
   - `omnivault-signer-X.Y.Z.apk`
   - `SHA256SUMS`
   - `release-manifest.json` *(optional)*
2. Verify the SHA-256 checksum:
   ```bash
   sha256sum -c SHA256SUMS
   ```
3. *(Optional, if Android `build-tools` is installed)* Check the APK signing certificate directly:
   ```bash
   apksigner verify --print-certs omnivault-signer-X.Y.Z.apk
   ```
   > **Format note:** `apksigner` prints the certificate SHA-256 in **lowercase without colons** (`a1b2c3...`), whereas release notes display **uppercase with colons** (`A1:B2:C3:...`). Both represent the exact same 64 hex characters. Confirm they match the pinned fingerprint in the [README](../../README.md#pinned-signing-fingerprints--verification), release notes, and `release-manifest.json`.

---

## 2. Install Methods

### Method A: `adb install` (Best — Required for Air-Gapped Phones)
Installing over USB via `adb` avoids placing the APK in Android's shared `/sdcard/Download/` folder:
1. Temporarily enable **Developer options → USB debugging** on the phone.
2. Run:
   ```bash
   adb install omnivault-signer-X.Y.Z.apk
   ```
3. Turn **USB debugging** back **off** immediately after installing.

### Method B: Obtainium (Connected Phones Only — Never Air-Gapped Phones)
Because multiple OmniVault components (`desktop-v*`, `mcp-safe-browser-v*`, etc.) share this repository, configure Obtainium carefully so Desktop or CLI releases do not hide newer Signer releases:
1. Add App URL: `https://github.com/EchoBackVault/OmniVault-Releases`
2. Enable **Include pre-releases** (recommended, so no release is hidden).
3. Set **Filter APKs by regular expression** to:
   ```regex
   ^omnivault-signer-[0-9].*\.apk$
   ```
4. Enable **Fallback to older releases** in Obtainium settings. *(This ensures Obtainium continues scanning past any newer Desktop or CLI releases in the repo feed until it finds the latest `omnivault-signer-*.apk`.)*
5. **When checking for updates:** on Obtainium's main **Apps** screen, **pull down to refresh** so it fetches the latest release details properly.
6. **Always re-verify in AppVerifier** after every install or update.

### Method C: Direct Browser Download on Phone (Least Preferred)
1. First check **Settings → Apps → Special app access → All files access** and confirm no untrusted app has broad storage access.
2. Open the downloaded `.apk`, grant **Install unknown apps** only for that browser/file manager, install, and immediately switch **Install unknown apps** back **off**.

### Additional App Store Distribution: Accrescent & Google Play Store
**OmniVault Signer** is also planned for distribution via:
- **Accrescent:** A security-focused Android app store designed specifically for high-security app installations—enforcing strict cryptographic signing verification, isolated app updates, and minimal metadata exposure.
- **Google Play Store:** Standard managed updates for everyday Android devices.

---

## 3. Mandatory Post-Install Verification (Before Creating a Seed)

Before creating your 24-word recovery seed or adding accounts:

1. **Pin & verify the installed APK in AppVerifier:**
   - Install [AppVerifier](https://github.com/soupslurpr/AppVerifier).
   - Add package `org.omnivault.signer` with the signing certificate SHA-256 from the [README](../../README.md#pinned-signing-fingerprints--verification).
   - Confirm AppVerifier reports a **match** after install and after every future update.
2. **Verify Zero Network Permissions:**
   - Long-press the **OmniVault Signer** icon → **App info → Permissions** (and **Mobile data & Wi-Fi**).
   - Confirm there is **no Network / Internet access** and **no Install unknown apps** permission.

---

## 4. Updating Safely

- Install newer APKs directly **over** the existing installation—because the package ID and signing key remain the same, your sealed vault stays intact.
- **If Android ever says the update "conflicts" or the signature does not match: STOP.** Do not uninstall to "fix" it—uninstalling deletes your on-device vault, and a signature mismatch means the APK is not signed by the same key. If you ever must reinstall on a clean device, restore using your 24-word recovery seed and encrypted backup QR.
