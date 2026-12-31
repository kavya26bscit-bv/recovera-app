# Recovera Guide: Identifying Missing Account Security Steps

> **Scope:** A gap-analysis self-audit to catch the most commonly overlooked security weaknesses across email, social media, banking, cloud, and developer accounts.

---

## 1. Most Frequently Missed Security Steps

Check each item below — any unchecked box is a **security gap** worth closing:

### Critical Priority (Fix Today)
- [ ] **Primary email lacks unique password or strong 2FA** (Email controls password resets for almost every other account.)
- [ ] **Password reuse** across multiple sites, or minor variations (`Pass1!`, `Pass2!`).
- [ ] **Hidden email persistence not audited** (auto-forwarding rules, auto-delete/archive filters, send-as aliases, delegated access, or legacy POP/IMAP).
- [ ] **Active sessions and old devices never signed out** (shared laptops, sold phones, old browsers).
- [ ] **No offline backup / recovery codes saved** — risking permanent lockout if a phone is lost or broken.

### High Priority (Fix This Week)
- [ ] **Relying only on SMS OTP** instead of an authenticator app, passkey, or hardware security key.
- [ ] **No carrier account PIN / SIM lock** to protect against SIM-swap attacks.
- [ ] **Stale or inaccessible recovery email / phone number** (e.g., old college/work inbox or deactivated SIM).
- [ ] **Third-party connected apps (OAuth) and API/SSH keys never reviewed** or revoked after no longer needed.
- [ ] **Missing instant login and bank transaction alerts.**

### Medium Priority (Ongoing Hygiene)
- [ ] **No password manager** (storing passwords in notes, chats, spreadsheets, or screenshots).
- [ ] **OS, browser, apps, or extensions left outdated**, or unknown browser extensions installed.
- [ ] **Breach exposure never checked** (`haveibeenpwned.com`).
- [ ] **Business/creator page admin roles** not cleaned up after team changes.
- [ ] **No periodic data exports/backups** (photos, contacts, important documents, repositories).
- [ ] **Over-shared personal info** on public profiles (birthday, phone, address, ID/boarding-pass photos).

---

## 2. Quick Risk-Scoring Summary

Count how many **Critical** or **High Priority** items above are still unchecked:

| Unchecked Critical/High Items | Current Risk Level | Recommended Next Action |
| --- | --- | --- |
| **0** | Strong | Run a quick quarterly audit of active devices and OAuth apps |
| **1–2** | Moderate | Close the remaining gaps this week using the guides below |
| **3–5** | High | Lock down your primary email, passwords, and 2FA today |
| **6+** | Urgent | Treat your core accounts as exposed until rotated, signed out, and hardened |

---

## 3. Recommended Remediation Order

1. **Secure your primary email first** → [Email Account Security Guide](email-security-guide.md)
2. **Replace weak/reused passwords** → [Strong Password Creation Guide](strong-password-guide.md)
3. **Upgrade 2FA & save offline backup codes** → [Two-Factor Authentication Guide](two-factor-auth-guide.md)
4. **Update recovery email & backup phone (+ carrier PIN)** → [Recovery Email Guide](update-recovery-email-guide.md) · [Backup Phone Guide](backup-phone-guide.md)
5. **Inspect recent logins & active devices** → [Suspicious Login Activities Guide](suspicious-login-guide.md)
6. **Protect social profiles & personal info** → [Social Media Guide](social-media-security-guide.md) · [Personal Info Guide](personal-info-security-guide.md)
7. **Run full end-to-end check** → [Master Account Recovery Checklist](account-recovery-checklist.md)
