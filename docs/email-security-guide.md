# Recovera Guide: Securing Your Email Account

> **Scope:** Actionable hardening checklist to protect your primary email inbox — the "master key" tied to banking, social media, and password resets.

---

## 1. Lock Down Sign-In Credentials

- [ ] **Set a unique, strong password or passphrase** (14+ characters) used nowhere else.
- [ ] **Enable 2-Factor Authentication (2FA):**
  1. Best: **Passkey** or **hardware security key** (phishing-resistant)
  2. Strong: **Authenticator app** (TOTP)
  3. Fallback only: **SMS OTP** (vulnerable to SIM swapping)
- [ ] **Generate and store backup recovery codes offline** (printed in a safe place or in a separate encrypted vault).
- [ ] **Never reuse your email password** for any shopping, social, or forum account.

---

## 2. Audit Hidden Persistence & Access Settings

Attackers often leave backdoors inside inbox settings even after you change your password. Inspect every item below:

- [ ] **Auto-forwarding rules:** Remove any unknown forwarding email addresses.
- [ ] **Inbox filters & rules:** Delete suspicious rules that auto-archive, mark as read, or trash security alerts (e.g., emails containing "password", "bank", "OTP", "alert").
- [ ] **Send-as / Alias addresses:** Check that no unauthorized reply-to or send-as addresses were added.
- [ ] **Inbox delegation / Shared access:** Revoke any delegated users who should not read or send your mail.
- [ ] **App passwords & legacy protocols:** Delete unused app passwords and disable **POP/IMAP** if you do not use them with a desktop mail client.
- [ ] **Third-party connected apps (OAuth):** Revoke access for unfamiliar or outdated apps, browser extensions, and games.

---

## 3. Check Devices, Sessions & Recovery Info

- [ ] Review **Recent sign-in / security activity** for unfamiliar locations, browsers, or IP addresses.
- [ ] **Sign out all other active devices and sessions.**
- [ ] Verify your **recovery email address** belongs to a separate, equally well-secured inbox.
- [ ] Verify your **recovery phone number** is current and still owned by you.
- [ ] Turn on **security alert notifications** for new logins and password changes.

---

## 4. Provider Security Checkup Paths

| Email Provider | Where to Review Security |
| --- | --- |
| **Gmail / Google** | `myaccount.google.com/security-checkup` |
| **Outlook / Microsoft** | `account.microsoft.com/security` |
| **iCloud Mail / Apple** | `account.apple.com` → Sign-In and Security |
| **Yahoo Mail** | `login.yahoo.com/account/security` |
| **Proton Mail** | `account.proton.me` → Account and password / Security |

---

## 5. Ongoing Email Safety Habits

- **Separate sensitive accounts:** Consider using a dedicated email address exclusively for banking, government, and critical services.
- **Use email aliases** when signing up for newsletters or unfamiliar websites so your primary inbox stays harder to target.
- **Disable automatic remote image loading** if you frequently open unknown emails (prevents read-tracking pixels).
- **Watch for phishing red flags:** Urgent deadlines, mismatched sender domains, unexpected attachments, or links asking you to re-enter your email password.
- **Monitor breaches:** Check periodically on `haveibeenpwned.com` and rotate passwords immediately if a linked service is breached.
- **Protect your phone too:** A SIM lock / carrier account PIN helps prevent SIM-swap attacks targeting SMS recovery codes.

---

## 6. Quick Verification Summary

You are well protected when all five are true:
1. Unique 14+ character password stored in a password manager
2. Passkey or authenticator-app 2FA enabled + backup codes stored offline
3. No unknown forwarding rules, filters, delegates, or OAuth apps
4. Verified recovery email and phone number under your control
5. Active sessions limited strictly to devices you recognize
