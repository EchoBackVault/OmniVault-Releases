# Regulated Professionals (CPAs, Attorneys, Financial Advisors)

> **Delegate portal downloads, inbox triage, and financial reconciliation—without leaving client files on your laptop or exposing raw client records to third-party AI clouds.**

---

## The Problem with Conventional AI Tools

CPAs, attorneys, independent financial advisors, therapists, and executive recruiters handle strictly regulated client data every day. Traditional AI assistants force an unacceptable trade-off:
- **Local browser extensions & desktop agents** download tax PDFs, bank statements, and brokerage exports straight into `~/Downloads`, exposing client PII to any malware or browser vulnerability on your machine.
- **Cloud AI platforms** (such as centralized agent hubs relying on cloud app connectors and third-party MCP servers) ask you to hand over long-lived **OAuth tokens** and raw client documents to multi-tenant vendor servers—creating a centralized platform-breach blast radius while still locking out banks, government portals, and healthcare systems that do not offer MCP or OAuth APIs.

---

## How OmniVault Protects Client Confidentiality

### 1. Zero-OAuth-Token "Your Own Cloud Laptop" & Zero Local Client Files
- Every client portal session and document workflow runs inside an **isolated, hardware-attested Confidential Cloud VM**—acting as **your own disposable cloud laptop** with **zero stored platform OAuth tokens**.
- Works natively with banking, tax, government, and healthcare portals that never expose OAuth or MCP connectors.
- Before any sensitive task starts, OmniVault's **Pre-Task Website Health, Integrity & Latency Gate** checks target site availability, TLS/transport integrity, and response latency so broken or suspicious portals are caught before credentials are ever entered.
- Your desktop client ([OmniVault Desktop](../guides/desktop-install.md)) acts strictly as a low-privilege viewer: **client PDFs, session cookies, and banking tokens never land on your laptop's disk.**
- Strict workspace separation keeps **Work** and **Personal** sessions completely isolated.

### 2. Derived Views: Verifiable Math Outside the AI Model
- When reconciling statements, checking totals, or auditing invoices, **Derived Views** compute exact totals deterministically outside the AI model.
- The AI assists with workflows and summaries without receiving raw account numbers or unmasked sensitive rows—eliminating arithmetic hallucinations and minimizing data exposure.

### 3. Zero-Knowledge Vault with Hybrid Post-Quantum Encryption
- Sensitive client records are stored encrypted in your **Zero-Knowledge Document Vault** using hybrid post-quantum encryption.
- Cloud infrastructure stores ciphertext only and cannot decrypt your vault without explicit hardware-verified authorization from your phone.

### 4. Hardware-Verified Client Approvals
- Before any external email, portal submission, or document export happens, your phone ([Companion](../guides/companion-guide.md) or air-gapped [Signer](../guides/signer-user-guide.md)) presents a clear **WYSIWYS ("What You See Is What You Sign")** summary showing the exact destination and action—protected with hybrid post-quantum signatures.

---

## Typical Professional Workflows
- **Tax & Bookkeeping Season:** Log into client bank/payroll portals in disposable cloud sandboxes, reconcile totals via Derived Views, and leave zero client PDFs on your travel or office laptop.
- **Legal & M&A Review:** Open untrusted opposing-counsel links or attachments through **Safe Open** so risky documents never execute on your workstation.
- **Client Advisory:** Keep sensitive client balances masked behind a privacy screen in shared workspaces until you deliberately reveal them.
