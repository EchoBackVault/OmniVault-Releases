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
- Every client portal session and document workflow runs inside an **isolated, hardware-attested Confidential Cloud VM** (`AMD SEV-SNP` / `Intel TDX`).
- Your desktop client ([OmniVault Desktop](../guides/desktop-install.md)) acts strictly as a low-privilege thin viewer: **client PDFs, session cookies, and banking tokens never land on your laptop's SSD.**
- Strict workspace separation keeps **Work** and **Personal** sessions in completely separate isolated environments.

### 2. Derived Views: Deterministic Rust Math Bypassing the AI Model
- When reconciling statements, checking totals, or auditing invoices, **Derived Views** extract and compute exact numbers inside deterministic Rust code outside the AI model.
- The LLM assists with structure and summaries without receiving raw account numbers or sensitive unmasked rows—eliminating hallucinated math and minimizing AI exposure.

### 3. Zero-Knowledge Vault with Post-Quantum Encryption
- Sensitive client records can be sealed directly into your **Zero-Knowledge Document Vault** using hybrid post-quantum encryption (`X-Wing` HPKE combining `X25519` + NIST `ML-KEM-768`).
- Cloud infrastructure stores ciphertext only and cannot decrypt your vault without explicit hardware-verified authorization from your phone.

### 4. Hardware-Verified Client Approvals
- Before any external email, portal submission, or document export happens, your phone ([Companion](../guides/companion-guide.md) or air-gapped [Signer](../guides/signer-user-guide.md)) presents a clear **WYSIWYS ("What You See Is What You Sign")** card showing the exact destination and action—signed with hybrid `P-256 + ML-DSA-65`.

---

## Typical Professional Workflows
- **Tax & Bookkeeping Season:** Log into client bank/payroll portals in disposable cloud sandboxes, reconcile totals via Derived Views, and leave zero client PDFs on your travel or office laptop.
- **Legal & M&A Review:** Open untrusted opposing-counsel links or attachments through **Safe Open** so malicious documents execute inside disposable pixels, never on your workstation.
- **Client Advisory:** Use **Privacy Curtain / PSC Mode** in shared spaces so sensitive client balances stay masked until you deliberately hold to peek.
