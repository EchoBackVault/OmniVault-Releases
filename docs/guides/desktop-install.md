# OmniVault Desktop Client — Install & Power Control

The **OmniVault Desktop** client (`desktop-vX.Y.Z`) is a lightweight, low-privilege thin client. Unlike conventional AI browsers, it **never bundles a local browser engine or executes untrusted web pages locally**—all browsing runs inside your isolated Confidential Cloud VM or local isolated VM, streaming safe visuals and crisp native views to your screen.

---

## 1. Download & Verify

> **Current Release (`desktop-v0.1.4`):** **Linux x64** release for **Ubuntu 24.04+** (`.deb`) and **Fedora 44+** (signed `.rpm`, supporting both `dnf` and immutable `rpm-ostree` desktops such as Fedora Silverblue / Sway Atomic) featuring **Home Guard** (unprivileged local security checkup). Cloud browsing workspaces, Windows, and macOS installers will follow in upcoming releases.
>
> **Security Tip (Zero-Click Defense):** For stronger protection against malicious no-click exploits, gaming, rootless containers, and fast computer-use automation (**Meta Muse**, **Claude Duet**, **OpenAI Dot**, **OpenAI Skydive**), consider an immutable OS (**Fedora Sway Atomic**, **Bazzite 64-bit**, or **SteamOS**). You can run a **Distrobox** container with **latest Ubuntu** for wider app support—see the [Hardened OS Guide](./hardened-os-guide.md).

1. Open the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases) and find the latest `desktop-vX.Y.Z` release.
2. Download the package for your platform along with the verification files:
   - **Linux (Ubuntu 24.04+ x64):** `omnivault-desktop-X.Y.Z-linux-amd64.deb`
   - **Linux (Fedora 44+ x86_64, including Silverblue / Sway Atomic):** `omnivault-desktop-X.Y.Z-1.x86_64.rpm` *(OpenPGP-signed)*
   - **Verification & installer files:** `install.sh`, `omnivault-rpm-signing-key.asc`, `SHA256SUMS`, `SHA256SUMS.asc`
   - **Windows (x64):** `omnivault-desktop-X.Y.Z-windows-x64.msi` *(upcoming)*
   - **macOS:** `omnivault-desktop-X.Y.Z-macos-*.dmg` *(upcoming)*
3. Verify the OpenPGP signature and checksums before installing:
   ```bash
   # Import the official OmniVault Desktop OpenPGP public key
   gpg --import omnivault-rpm-signing-key.asc
   # Confirm fingerprint matches: 91CD 1837 AD2E 9C88 08CC  E6DD 3E39 40DC 8AB2 1E3E
   gpg --fingerprint 3E3940DC8AB21E3E

   # Verify SHA256SUMS signature and file checksums (covers both .deb and .rpm)
   gpg --verify SHA256SUMS.asc SHA256SUMS
   sha256sum -c SHA256SUMS --ignore-missing
   ```
4. **Install, launch, and uninstall:**
   - **Recommended (Ubuntu, Fedora `dnf`, or Fedora `rpm-ostree`):**
     ```bash
     chmod +x install.sh
     ./install.sh             # Checks OS, verifies SHA256SUMS (+ RPM signature on Fedora), then installs
     ```
   - **Manual — Ubuntu / Debian (`.deb`):**
     ```bash
     sudo apt install ./omnivault-desktop-X.Y.Z-linux-amd64.deb
     omnivault                # Launch OmniVault Desktop (or open from your applications menu)
     omnivault --uninstall    # Cleanly close, remove user data, and uninstall via apt
     ```
   - **Manual — Fedora (signed `.rpm`):**
     ```bash
     sudo rpm --import omnivault-rpm-signing-key.asc
     rpm -K omnivault-desktop-X.Y.Z-1.x86_64.rpm   # Expect: digests signatures OK
     sudo dnf install ./omnivault-desktop-X.Y.Z-1.x86_64.rpm
     # On immutable Fedora (Silverblue / Sway Atomic):
     # sudo rpm-ostree install ./omnivault-desktop-X.Y.Z-1.x86_64.rpm && systemctl reboot
     omnivault                # Launch OmniVault Desktop (or open from your applications menu)
     omnivault --uninstall    # Cleanly close, remove user data, and uninstall via dnf / rpm-ostree
     ```
   Both `.deb` and `.rpm` packages install the exact same `root:root` binaries with **zero install-time scripts running as root**.
   - **Windows (PowerShell):**
     ```powershell
     Get-FileHash .\omnivault-desktop-X.Y.Z-windows-x64.msi -Algorithm SHA256
     # Compare the output hash with the matching line in SHA256SUMS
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
