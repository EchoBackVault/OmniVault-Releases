# Regulated Professionals (CPAs, Attorneys, Financial Advisors)

> **Delegate portal downloads, inbox triage, and financial reconciliation—without leaving client files on your laptop or exposing raw client records to third-party AI clouds.**

---

## The Problem with Conventional AI Tools

CPAs, attorneys, independent financial advisors, therapists, and executive recruiters handle strictly regulated client data every day. Traditional AI assistants force an unacceptable trade-off:
- **Local browser extensions & desktop agents** download tax PDFs, bank statements, and brokerage exports straight into `~/Downloads`, exposing client PII to any malware or browser vulnerability on your machine.
- **Cloud AI platforms** ask you to upload raw client documents and OAuth credentials to multi-tenant vendor servers—often without hardware-enforced isolation or post-quantum protection against long-term data harvesting.

---

## How OmniVault Protects Client Confidentiality

### 1. Zero Local Client Files on Your Device
- Every client portal session and document workflow runs inside an **isolated, hardware-attested Confidential Cloud VM**.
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
