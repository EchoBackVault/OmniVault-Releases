# OmniVault Signer — User Guide (Offline 2FA Authenticator & Hardware Tx Signer)

**OmniVault Signer** is a standalone, zero-`INTERNET` **Authenticator app / 2FA code vault** (fully compatible with **Google Authenticator, Microsoft Authenticator, and Authy** QR codes — standard **RFC 6238 TOTP** with `SHA-1`, `SHA-256`, and `SHA-512`, 6–8 digits) and a hardware-backed **Tx Signer** for both OmniVault approvals and external **RFC 6287 OATH OCRA** banking/enterprise portals. You can use it on Day 1 as a free, zero-account offline authenticator.

---

## Why OmniVault Signer Is Safer Than Mainstream Authenticator Apps

| Security Property | Typical Mobile 2FA / Authenticator Apps | **OmniVault Signer** |
| :--- | :--- | :--- |
| **Network permissions** | Request `INTERNET` for sync, analytics, or ads | **Zero `INTERNET` permission** enforced at build & release verification |
| **Biometric enforcement** | Often allow fallback to device PIN/pattern | **Strict hardware-backed strong biometrics only**—never downgrades to device PIN/pattern |
| **Memory exposure** | Decrypt all accounts into app memory at unlock | **Single-entry decryption**—list stays masked (`••• •••`); tapping reveals one code briefly, then clears memory |
| **Clipboard & screen capture** | One-tap copy exposes codes to clipboard sniffers; screenshots often allowed | **No clipboard writes**; screenshots, screen recording, and overlay tapjacking are blocked |
| **Recovery seed entry** | Uses Android's system keyboard (risk of cloud sync / learning dictionary) | **Custom in-app word keyboard**—no third-party keyboard ever sees your 24 words |
| **Backups** | Unencrypted exports or proprietary cloud sync | **24-word recovery seed + encrypted multi-frame QR backup** (restore never overwrites existing accounts) |
| **Clock & phishing defense** | Accepts arbitrary `otpauth://` links and system clock drift silently | **Hardened QR parser** rejects deceptive links; **Pulse-Tap** & rollback guard stop future-code harvesting |
| **Standards & signing strength** | Legacy **SHA-1** 6-digit TOTP only | **RFC 6238 TOTP** (`SHA-1`, `SHA-256`, `SHA-512`, 6–8 digits), **RFC 6287 OATH OCRA** challenge-response for external bank/enterprise portals, and **hybrid post-quantum** OmniVault transaction approvals |

---

## 1. First-Time Setup & Recovery Seed

1. **Create your vault** with strong biometric authentication (fingerprint or Class 3 face unlock).
2. **Create your 24-word recovery seed before adding real accounts:**
   - Open **Backup & recovery** and follow the biometric prompt.
   - Write down all 24 words in order on paper or metal (never screenshot or store them in cloud notes).
   - Confirm the verification words using the **in-app word keyboard**.
3. **Export your encrypted backup QR:**
   - Open **Backup & recovery → Export backup QR**.
   - Scan or save all displayed QR frames (you can advance manually or use auto-advance).
   - Confirm only after every frame has been saved—**your 24 words + encrypted backup QR are both needed to restore**, keeping backups useless to anyone who finds only one piece.

---

## 2. Authenticator App / 2FA Codes (RFC 6238 TOTP)

Works anywhere you see *"Scan QR code with Google Authenticator, Microsoft Authenticator, or Authy"*—supporting standard **RFC 6238 TOTP** with **SHA-1, SHA-256, and SHA-512** and **6–8 digit codes**.

- **Scan QR (`otpauth://`) or enter manually:**
  - Suspicious links (such as issuer mismatches, duplicate parameters, or hidden control characters) are blocked automatically.
  - Existing accounts are never silently overwritten—replacing a secret requires explicit confirmation and a fresh strong biometric check.
- **Viewing a code:**
  - Your account list remains masked (`••• •••`) by default.
  - Tap a single account to reveal its 6–8 digit code briefly (auto-masks afterward).
  - Locking the screen or switching away from the app immediately clears unlocked keys from memory.

---

## 3. Tx Signer: Interactive Signing & Challenge-Response

The **Tx Signer** tab handles interactive, context-bound signing and challenge-response in **two clearly separated sections**:

### A. OmniVault Approvals (Gold Standard)
- Hardware-verified **WYSIWYS ("What You See Is What You Sign")** approval cards signed with **hybrid post-quantum signatures** (classical + NIST-standardized `ML-DSA`).
- Used for high-stakes OmniVault actions—such as payments, external sends, confidential document releases, and emergency **Hard Power Off**.
- You inspect the exact action summary on your offline Signer screen before authorizing with strong biometrics.

### B. External Bank & Portal Challenge-Response (RFC 6287 OATH OCRA)
- Under **EU PSD2 Strong Customer Authentication (SCA)** (and upcoming **PSD3**), European banks must enforce **Dynamic Linking**—cryptographically tying a payment authorization code to the specific amount and payee.
- While most retail consumer banks wrap OCRA inside their own branded mobile app (or proprietary PhotoTAN/Cronto tokens), **European corporate/commercial banking, Swiss/EU private wealth portals, and enterprise IAM platforms** (such as **PrivacyIDEA**, **Thales**, **HID**, and **Protectimus** OATH OCRA suites) expose standard **RFC 6287 OCRA**.
- **How to use it:**
  1. Enroll your portal's OCRA account via **Scan OCRA QR** (`otpauth://ocra/...`) or manual entry (secret key + RFC 6287 OCRA suite).
  2. Select the enrolled OCRA account in **Tx Signer → External Bank / Portal Challenge-Response**.
  3. Enter or scan the portal's challenge value (`Q`) and review the displayed challenge carefully.
  4. Authorize to receive your **6–8 digit response code**, which automatically masks shortly afterward (with zero clipboard writes).
- **Important boundary:** RFC 6287 OCRA is **strictly for third-party portals**—it is never a substitute for OmniVault's own hybrid post-quantum WYSIWYS approvals.

---

## 4. Air-Gap Seal (`AIR-GAPPED — VERIFIED OFFLINE`)

If you run OmniVault Signer on a dedicated offline Android phone:
1. Sideload the verified APK once via `adb install`, then turn USB debugging off.
2. Remove the SIM card, enable **Airplane Mode**, and keep **Wi-Fi and Bluetooth off**.
3. Create your 24-word recovery seed while all radios are off.

When your seed was created completely offline and no radio has turned on since, Signer displays the green **`AIR-GAPPED — VERIFIED OFFLINE`** badge. If a radio is ever enabled later, the seal breaks permanently and records the timestamp so you can audit device integrity honestly.

---

## 5. Pulse-Tap Clock Verification

TOTP codes depend on accurate time, and silent clock manipulation can be used for future-code harvesting.
- If your offline phone's clock drifts (or after a battery drain / clock reset), open **Pulse-Tap** in **Backup & recovery**.
- Compare against a trusted reference clock and tap cleanly on `:00` (and optionally `:10`).
- Small adjustments apply seamlessly; large or backward clock shifts trigger an explicit security warning and require strong biometric confirmation.

---

## 6. Failed-Unlock Wipe Protection

To protect against physical coercion or device theft:
- After you confirm a current backup exists, Signer arms a configurable **failed-unlock wipe limit**.
- If the limit is reached on the unlock biometric prompt, Signer erases the local sealed vault and key material.
- The wipe never arms until your latest accounts are backed up—preventing accidental lockout from unbacked-up secrets. Changing the wipe limit requires fresh biometric confirmation.
