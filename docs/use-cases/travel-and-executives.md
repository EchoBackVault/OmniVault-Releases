# Travelers, Founders & Executives

> **Work from any hotel, airport, or borrowed laptop—carrying zero sensitive files, zero banking cookies, and an instant `< 5 s` Hard Power Off switch in your pocket.**

---

## Why Traditional Laptops Fail on the Road

When you travel internationally or work from high-risk networks, your laptop is a single point of catastrophic exposure:
- **Physical theft or loss** puts cached Chrome profiles, session cookies, tax folders, and corporate SSO tokens at risk—even behind full-disk encryption if the device is snatched while unlocked.
- **Border inspections & device seizures** expose years of cached downloads, browser history, and synced 2FA clouds sitting on your travel hardware.
- **Untrusted Wi-Fi & compromised endpoints** turn a single malicious link into persistent spyware on your primary machine.

---

## How OmniVault Protects You Everywhere

### 1. Travel Mode: Lawful Data Minimization by Design
- Keep your sensitive browser sessions, encrypted documents, and master keys out of your travel bag completely.
- Before crossing a border or heading into a high-risk trip, activate **Travel Mode**:
  - Your cloud workspace transitions cleanly to **Hard Power Off**, shredding active cloud RAM down to **zero running VMs** (`active_vms = 0` signed receipt).
  - Your travel laptop holds **zero banking cookies, zero vault decryption keys, and zero downloaded PDFs**.
- When you arrive at a trusted destination, resume your exact workspace in seconds from any thin client (`Windows`, `macOS`, `Linux`)—leaving zero trace when you sign out.

### 2. `< 5 s` Biometric Hard Power Off
- Suspect a compromised laptop, lost device, or unauthorized access?
- Tap **Hard Power Off** from [OmniVault Companion](../guides/companion-guide.md) (or your paired watch quick-control widget) with a biometric check:
  - Active cloud VMs are terminated and wiped in **under 5 seconds**.
  - Optional token revocation cuts active delegated sessions immediately.
  - You receive a signed confirmation receipt proving `active_vms = 0`.

### 3. Air-Gapped Offline TOTP & High-Assurance Signer
- Keep your highest-value 2FA codes on a dedicated offline Android device running [OmniVault Signer](../guides/signer-user-guide.md)—zero `INTERNET` permission, `AIR-GAPPED — VERIFIED OFFLINE` posture badge, StrongBox/TEE biometric lock, and configurable failed-unlock auto-wipe (5–10 attempts) backed up via encrypted offline QR frames.

### 4. Protected Sensitive Mode (PSC)
- Even if you suspect your mobile phone screen or notifications could be watched or mirrored, **PSC Mode** lets you unlock high-sensitivity sessions strictly on your laptop using hardware biometrics (`Windows Hello` / `Touch ID` / `FIDO2`), severed from AI models and mobile mirroring, with masked **Privacy Curtain** hold-to-peek rendering.
