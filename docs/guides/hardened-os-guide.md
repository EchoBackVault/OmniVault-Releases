# Hardened OS Recommendations — Zero-Click Defense for Desktop & Mobile

OmniVault isolates risky web sessions, games, and autonomous AI agents—but hardening the underlying operating system adds an essential layer of defense against **malicious no-click (zero-click) exploits**, persistent malware, and compromised apps.

---

## 1. Immutable Desktop Linux (Games, Rootless Containers & Fast Computer-Use Agents)

For users running games, developer tools, or **computer-use automation** with modern AI agents (**Meta Muse**, **Claude Duet**, **OpenAI Dot**, **OpenAI Skydive**, and similar tools), an **immutable (atomic) Linux desktop** provides a dramatically smaller attack surface and instant rollback if anything goes wrong:

| OS Option | Best For | Why It Excels |
| :--- | :--- | :--- |
| **Fedora Sway Atomic** | Ultra-lightweight, fast UI & AI computer-use automation | Minimal tiling window manager (Wayland), read-only base OS, fast boot, low memory overhead, and deterministic window layouts that pair cleanly with computer-use agents. |
| **Bazzite (64-bit)** | Gaming + everyday productivity + secure agent workflows | Immutable Fedora-based OS tuned for gaming, modern GPUs, and handheld/desktop hardware, with built-in support for Flatpak and rootless containers. |
| **SteamOS** | Dedicated gaming & appliance-like isolation | Read-only root filesystem with atomic updates and rollback—ideal for keeping gaming libraries separate from sensitive work or banking environments. |

### Key Security & Usability Benefits
- **Resilience against malicious no-click exploits:** A read-only, atomically updated base filesystem prevents silent, persistent system tampering. If an update or session ever looks suspicious, you can roll back cleanly to the previous known-good OS image.
- **Rootless containers by default:** Run browsers, scripts, and AI agent sandboxes in unprivileged, rootless containers (e.g., Podman / Flatpak) so an exploit inside one app cannot gain system-wide root privileges.
- **Lightweight, fast UI for computer-use agents:** Tiling Wayland desktops like Sway offer snappy responsiveness, crisp rendering, and predictable geometry—ideal for driving computer-use automation with agents like **Meta Muse**, **Claude Duet**, **OpenAI Dot**, or **OpenAI Skydive**.
- **Wider app support with Distrobox (e.g., latest Ubuntu):** Need a `.deb` package, developer toolchain, or desktop app that isn't packaged as a Flatpak? Use **Distrobox** to run a **latest Ubuntu** (or Debian/Arch/Fedora) rootless container inside your immutable host. You get full access to the latest OS packages and wider application support—including **OmniVault Desktop**—without modifying or weakening the immutable base system.

```bash
# Example: Create and enter a rootless latest-Ubuntu container via Distrobox
distrobox create --name ubuntu-latest --image ubuntu:latest
distrobox enter ubuntu-latest
```

---

## 2. Hardened Mobile OS — GrapheneOS

Your phone holds your most sensitive authentication keys, 2FA seeds, and approval prompts. To maximize privacy and defend against **malicious no-click / zero-click mobile exploits**, we strongly recommend **GrapheneOS** on supported hardware:

- **Google Pixel** devices (officially supported hardware-backed security model, fast monthly firmware/OS updates)
- **Motorola Signature 27** devices

### Why GrapheneOS Matters for High-Security Users
- **Hardened memory & exploit mitigations:** Dramatically raises the cost of zero-click messaging, browser, and baseband/OS exploitation.
- **Strict per-app sandboxing & Network/Sensor toggles:** You can strip network, sensor, and storage permissions cleanly—even for apps you keep in separate user profiles.
- **Verified boot & rapid security patching:** Ensures the OS image itself has not been tampered with between reboots.
- **Great pairing with OmniVault Signer:** Even on a hardened GrapheneOS device, **OmniVault Signer** requests **zero `INTERNET` permission**—giving you defense-in-depth for offline 2FA codes, OCRA challenges, and hardware-backed transaction signing.

---

## 3. Quick Zero-Click Hardening Checklist

1. **Use an immutable desktop OS** (`Fedora Sway Atomic`, `Bazzite 64-bit`, or `SteamOS`) for daily gaming, rootless containers, and AI computer-use agents.
2. **Use Distrobox (`ubuntu:latest`)** when you need wider Ubuntu/Debian app compatibility without unlocking the host OS.
3. **Run GrapheneOS** on supported mobile devices (**Google Pixel** or **Motorola Signature 27**) and keep automatic security updates enabled.
4. **Separate untrusted browsing from sensitive accounts:** Keep risky links, downloads, and autonomous agent tasks inside isolated containers or OmniVault sandboxes.
5. **Verify every OmniVault release** (`SHA256SUMS`, plus **AppVerifier** on Android) before creating seeds or entering credentials.
