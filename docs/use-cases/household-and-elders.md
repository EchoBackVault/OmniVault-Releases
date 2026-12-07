# Households & Elder Care

> **Protect family members from phishing links, silent subscription creep, and unauthorized transfers—with simple 1-tap Safe Open and 2-of-2 Co-Approval.**

---

## Everyday Protection Without Technical Friction

Modern scams target families and older adults through realistic SMS delivery links, fake invoice PDFs, and high-pressure phone calls. Standard browsers and mainstream 2FA apps leave critical gaps:
- Clicking a single bad link in email or SMS runs active web scripts directly on your family's PC or phone.
- Standard authenticator apps sync seeds to cloud accounts or copy codes to the shared clipboard where other apps can read them.
- Adult children helping aging parents manage bills often face an all-or-nothing choice: either zero visibility or sharing raw bank logins.

---

## How OmniVault Helps Families

### 1. Safe Open: Open Suspicious Links & PDFs in Disposable Pixels
- Share any questionable link or attachment from email or SMS into **Safe Open**:
  - Opens in seconds inside a **disposable remote sandbox**—streaming safe pixels to your screen while malicious scripts, drive-by downloads, and cross-site ad trackers (such as Meta Pixel) are blocked from ever touching your device.
  - Clear trust badges distinguish public web previews from hardware-attested private document sessions.
  - When you close the window, the disposable session and all cookies vanish.

### 2. Monthly Bill & Subscription Audit (Derived Views)
- Spot forgotten subscriptions, duplicate charges, and quiet price hikes automatically.
- **Derived Views** process statements using deterministic Rust calculations outside the AI model, giving your household clean, verifiable summaries without feeding raw bank records into vendor training pipelines.

### 3. 2-of-2 Elder-Care Co-Approval
- Protect aging parents from high-dollar wire scams or coerced purchases without taking away their everyday independence:
  - Routine low-value activity works smoothly with normal confirmations.
  - Transfers, payments, or account changes above a **user-configured dollar threshold** require **2-of-2 Co-Approval**—both the account holder and a designated family co-approver must confirm on their own phone screens before execution.

### 4. Safer Everyday 2FA with Offline Signer
- Replace cloud-synced authenticator apps with [OmniVault Signer](../guides/signer-user-guide.md):
  - **Zero network access**—codes never leave the phone over the internet.
  - **15-second single-code reveal**—other codes remain masked (`••• •••`), and nothing is exposed to the clipboard.
  - **Phishing-resistant QR check**—malformed or deceptive `otpauth://` links are caught before import.
