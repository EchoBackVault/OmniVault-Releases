# Developers & AI Coding Agents (MCP Safe Browser)

> **Give Claude Code, Cursor, Codex, and MCP-compatible agents real web access—without exposing your local cookies, local network, or API keys to indirect prompt injection.**

---

## Why Standard Agent Browser Tools Are Risky

Giving an AI coding agent a headless browser on your workstation creates severe attack paths:
- **Indirect prompt injection:** A malicious README, issue comment, or webpage instructs the agent to read `~/.ssh`, `~/.aws`, or local repo secrets and exfiltrate them via an HTTP request or form submission.
- **Local network pivoting (`SSRF`):** A browser running on your host can probe `localhost`, `127.0.0.1`, corporate intranet portals, or cloud metadata endpoints.
- **Tool-schema tampering:** Untrusted websites exposing dynamic tool definitions can silently mutate tool behavior mid-session.

---

## What MCP Safe Browser Provides

**MCP Safe Browser** (`mcp-safe-browser-vX.Y.Z`) is a standalone CLI implementing the **Model Context Protocol (MCP)**—built to drop straight into **Claude Code**, **Cursor**, **Codex**, and other MCP clients.

### Key Security Guarantees
- **Full sandbox isolation:** Every browser session runs inside a hardware-isolated sandbox with full browser security controls enforced. Unsafe sandbox-bypass flags are refused.
- **Deterministic policy enforcement outside the AI:**
  - **Deny-by-default outbound access:** Agent browsing enforces explicit domain allowlists and blocks local/private network access.
  - **Untrusted-content gating:** Content fetched from untrusted web pages cannot silently trigger sensitive actions or reach unapproved destinations without explicit user approval.
  - **Pinned external tool behavior:** Site-exposed agent tools are constrained and gated against silent tampering.
- **Zero host credential leakage:** Your personal Chrome/Firefox cookies, SSH keys, and host environment remain completely unreachable from the browser sandbox.
- **Ephemeral sessions:** Cookies, caches, and temporary downloads are destroyed when the session closes.

---

## Installation & Quick Setup

1. Download the archive for your OS/architecture from the latest `mcp-safe-browser-v*` release on the [Releases page](https://github.com/EchoBackVault/OmniVault-Releases/releases), along with `SHA256SUMS`.
2. Verify the download checksum:
   ```bash
   sha256sum -c SHA256SUMS --ignore-missing
   ```
3. Extract the binary (`omnivault-mcp-safe-browser`) to a directory on your `PATH` (for example `~/.local/bin/`).
4. Add it to your MCP client configuration (example for `stdio` transport):
   ```json
   {
     "mcpServers": {
       "omnivault-safe-browser": {
         "command": "omnivault-mcp-safe-browser",
         "args": ["--transport", "stdio"]
       }
     }
   }
   ```
5. Review the agent's planned domain scope when prompted—actions outside the approved plan or involving writes/sensitive data are blocked unless explicitly approved.

*(See [Verification & Release Keys](../guides/verification-and-keys.md) for full release attestation checks.)*
