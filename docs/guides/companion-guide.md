# OmniVault Companion — WYSIWYS Approvals & Hard Power Off

**OmniVault Companion** (`companion-vX.Y.Z`) is your online mobile control plane for daily approvals and emergency shutdown.

---

## 1. What Companion Does

When an automated task or browser session attempts a consequential action—such as making a payment, sending an external email/message, connecting a new account, or unlocking a sensitive vault document—execution **pauses** outside the AI model until you review and approve it on your phone.

### WYSIWYS ("What You See Is What You Sign")
- Your phone receives an encrypted push notification and fetches the approval card.
- You inspect the exact action summary on your own phone screen (destination, action type, dollar limit or scope, expiration).
- Approving requires hardware biometric confirmation and generates a **hybrid post-quantum signature** bound to that exact request—so neither an AI prompt injection nor a tampered browser tab can swap the action after you tap.

---

## 2. Rapid Biometric Hard Power Off

If you lose your laptop, spot suspicious activity, or need to shut down your cloud workspace immediately:
1. Open **OmniVault Companion** (or your paired watch quick-control widget).
2. Trigger **Hard Power Off** and confirm with biometrics.
3. OmniVault terminates active cloud sessions in seconds, optionally revokes delegated tokens, and returns a signed shutdown confirmation.

### Watch Quick-Control Safety
Smartwatch companion controls are intentionally restricted to **safe fail-closed actions only**:
- **Deny** pending request
- **Pause** automation
- **Hard Power Off**

Approving spends, external sends, or vault releases always requires your phone's full screen and strong biometric check.

---

## 3. Installing & Verifying Preview Releases

- Download `omnivault-companion-preview-X.Y.Z.apk` and `SHA256SUMS` from the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases) under the matching `companion-vX.Y.Z` tag.
- Verify `SHA256SUMS` (and build provenance if published) as described in [Verification & Release Keys](./verification-and-keys.md).
- For Obtainium users: set the APK filter regex to `^omnivault-companion-preview-.*\.apk$`, enable **Include pre-releases**, and enable **Fallback to older releases**.
