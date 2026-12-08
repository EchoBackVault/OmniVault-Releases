# OmniVault Desktop Client — Install & Power Control

The **OmniVault Desktop** client (`desktop-vX.Y.Z`) is a lightweight, low-privilege thin client. Unlike conventional AI browsers, it **never bundles a local browser engine or executes untrusted web pages locally**—all browsing runs inside your isolated Confidential Cloud VM or local isolated VM, streaming safe visuals and crisp native views to your screen.

---

## 1. Download & Verify

1. Open the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases) and find the latest `desktop-vX.Y.Z` release.
2. Download the installer for your platform alongside `SHA256SUMS`:
   - **Windows (x64):** `omnivault-desktop-X.Y.Z-windows-x64.msi`
   - **macOS:** `omnivault-desktop-X.Y.Z-macos-*.dmg`
   - **Linux:** `omnivault-desktop-X.Y.Z-linux-*.AppImage` or `.deb`
3. Verify the checksum before opening the installer:
   - **Linux / macOS:**
     ```bash
     sha256sum -c SHA256SUMS --ignore-missing
     # On macOS if sha256sum is not installed:
     shasum -a 256 -c SHA256SUMS
     ```
   - **Windows (PowerShell):**
     ```powershell
     Get-FileHash .\omnivault-desktop-X.Y.Z-windows-x64.msi -Algorithm SHA256
     # Compare the output hash with the matching line in SHA256SUMS
     ```
4. *(Optional, when build provenance is published)* Verify GitHub build provenance:
   ```bash
   gh attestation verify omnivault-desktop-X.Y.Z-windows-x64.msi -R EchoBackVault/OmniVault-Releases
   ```

*(See [Verification & Release Keys](./verification-and-keys.md) for full details.)*

---

## 2. Why the Desktop Client Is Built Differently

- **No local browser attack surface:** Web pages, scripts, PDFs, and media codecs never execute inside the desktop app.
- **Zero local sensitive footprint:** Banking cookies, session tokens, and downloaded documents remain inside your isolated sandbox—never in `~/Downloads`.
- **Screen-capture protection & device health alerts:** Native window hardening shields sensitive displays from unauthorized local capture, and local health checks alert you to suspicious device activity with one-click lockdown.
- **Hardware biometric protection:** High-trust desktop sessions require hardware biometrics (`Windows Hello` / `Touch ID` / FIDO2 biometric security key) or a paired phone biometric confirmation—never a weak password alone.
- **High-trust actions stay on your phone:** Financial authorizations, zero-knowledge vault releases, and Hard Power Off are intentionally separated from the desktop and enforced on your phone's own screen ([Companion](./companion-guide.md) / [Signer](./signer-user-guide.md)).

---

## 3. The 5-State Power Control Model

OmniVault gives you explicit, verifiable control over when your cloud environment is running, paused, or completely wiped from memory:

| State | What Is Running | When to Use |
| :--- | :--- | :--- |
| **`Active`** | Interactive Confidential VM + active session display | Normal daily browsing, Derived Views, and task execution |
| **`Parked`** | Interactive VM stopped (`$0/hr` idle compute); scheduled read-only background checks may run | Between active sessions during the day |
| **`Automation Paused`** | All background scheduled automation halted | When you want zero background activity while keeping your configuration intact |
| **`Hard Power Off`** | All active cloud VMs wiped and powered off in seconds (with optional token revocation and signed shutdown confirmation) | Suspected laptop theft/compromise, emergencies, or before high-risk travel (triggered from your phone) |
| **`Travel Mode`** | Scheduled `Hard Power Off` window for trips—carrying zero sensitive files or keys on travel devices | International travel, border crossings, or temporary hardware use |
