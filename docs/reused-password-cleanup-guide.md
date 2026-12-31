# Recovera Guide: Checking and Removing Reused Passwords

> **Scope:** Step-by-step workflow to find every reused, similar, or breached password across your accounts, replace them in priority order, and eliminate password reuse permanently.

---

## 1. Why Reused Passwords Are So Dangerous

When a single small website suffers a data breach, attackers automatically test those leaked email + password pairs against email, banking, shopping, and social accounts (**credential stuffing**). Even changing just a number or symbol at the end (`MyPass1!`, `MyPass2!`) is easy for attackers to guess.

---

## 2. How to Find Reused & Compromised Passwords Safely

Use the **built-in audit / health check** inside your password manager or browser — never paste passwords into random third-party websites:

| Tool | Where to Run the Password Audit |
| --- | --- |
| **Google Password Manager** | `passwords.google.com` → **Checkup** (Compromised, Reused, Weak) |
| **Apple Passwords / iCloud** | Settings → **Passwords** → **Security Recommendations** |
| **Microsoft Edge** | Settings → Profiles → Passwords → **Password Monitor** |
| **Bitwarden** | Web Vault → Tools → **Reused Passwords / Exposed Passwords Report** |
| **1Password** | **Watchtower** → Reused passwords / Compromised websites |
| **Breach Lookup (email only)** | `haveibeenpwned.com` (checks emails — never asks for your password) |

---

## 3. Replace Reused Passwords in Priority Order

Do not try to change 100 passwords randomly — fix the highest-risk accounts first:

1. **Tier 1 (Do Today):** Primary email, password manager master passphrase, banking, UPI, and payment apps.
2. **Tier 2 (Same Day):** Cloud storage, Apple/Google/Microsoft IDs, work/school accounts, and developer accounts (GitHub, hosting).
3. **Tier 3 (This Week):** Social media, messaging, shopping sites with saved cards, and food/travel apps.
4. **Tier 4 (Cleanup):** Old forums, newsletters, and unused apps — **delete the account** instead of updating it if you no longer use it.

---

## 4. Safe Replacement Workflow

For each flagged account:

1. Open the **official site/app** directly (never via email links).
2. Generate a **brand-new random password** (16+ characters) inside your password manager (see [Strong Password Creation Guide](strong-password-guide.md)).
3. Save the new entry in your password manager immediately.
4. If the old password appeared in a breach, also **sign out of other active sessions** and verify **2FA / Passkeys** are turned on.
5. Re-run the password audit afterward to watch the **Reused** and **Compromised** counts drop to **0**.

---

## 5. Stop Reuse From Coming Back

- [ ] Let your password manager **auto-generate and autofill** every new login.
- [ ] Switch high-value accounts to **Passkeys** where supported.
- [ ] Run a quick **password checkup every 3–6 months** to catch old or breached logins.
- [ ] Delete unused accounts instead of letting old credentials sit online.
