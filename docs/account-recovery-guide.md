# Recovera Guide: Recovering a Hacked Digital Account

> **Scope:** Practical, step-by-step emergency playbook for regaining control of a compromised email, social media, banking, or cloud account and preventing repeat takeovers.

---

## 1. Immediate Triage (First 15 Minutes)

1. **Use a clean, trusted device.** If you suspect malware, switch to a different phone or computer before entering passwords or recovery codes.
2. **Do not pay anyone or click third-party "account recovery" ads.** Only use the official domain or mobile app of the service.
3. **Check whether you still have access:**
   - **Still signed in:** Immediately change the password, revoke other sessions, and review recovery phone/email settings.
   - **Locked out:** Jump straight to [Section 5: Locked-Out Recovery](#5-what-to-do-if-you-are-completely-locked-out).
4. **Prioritize your primary email first.** Whoever controls your main email can reset almost every other account linked to it.

---

## 2. Secure Your Primary Email & Device

1. Run a full malware/antivirus scan on your computer and remove suspicious browser extensions or unknown apps on your phone.
2. Change your primary email password to a **unique, strong passphrase** (14+ characters) that you have never used elsewhere.
3. Turn on **2-Factor Authentication (2FA)** — prefer an authenticator app or passkey/hardware security key over SMS when possible.
4. Check hidden email settings attackers often abuse:
   - Auto-forwarding rules
   - Filters that auto-delete security alerts
   - Recovery email address and recovery phone number
   - Connected third-party apps / delegated inbox access

---

## 3. Recovery Paths by Account Category

Use only the **official** recovery channels below (navigate directly rather than clicking email/SMS links):

| Account Type | Immediate Actions | Official Recovery Entry Point |
| --- | --- | --- |
| **Google** | Reset password, check Devices, review Third-Party Access & Security Checkup | `accounts.google.com/signin/recovery` |
| **Microsoft / Outlook** | Reset password, inspect Sign-in Activity, review forwarding & app passwords | `account.live.com/acsr` |
| **Apple Account** | Reset password on trusted device, review Apple Account Devices list | `iforgot.apple.com` |
| **Social Media** *(Instagram, Facebook, X, etc.)* | Use "My account was compromised" / "Can't reset password" in the official app; save selfie/ID verification confirmation codes | Official Help Center → Account Recovery |
| **Banking & Payments** | **Call the number on the back of your card immediately.** Freeze cards, dispute unauthorized transactions, and ask for an account alert | Bank's official phone line / app |
| **Developer & Cloud** *(GitHub, AWS, etc.)* | Revoke PATs, SSH keys, OAuth tokens, and API keys; rotate leaked secrets; check audit logs | Provider Security Settings / Support |

---

## 4. Lock Down the Account After Regaining Access

Once you are back in, complete every item below in order:

- [ ] **Sign out of all active sessions and devices** (except the clean device you are currently using).
- [ ] **Change the password** to a new unique password stored in a password manager.
- [ ] **Update recovery details** (recovery email, phone number, and security questions) so the attacker cannot re-enter.
- [ ] **Enable or reset 2FA / Passkeys** and regenerate **backup recovery codes** (store them offline).
- [ ] **Revoke unknown app passwords, OAuth grants, and API tokens.**
- [ ] **Remove unauthorized forwarding rules, filters, or secondary admins/members.**
- [ ] **Change passwords on any other accounts that reused the same password.**

---

## 5. What to Do If You Are Completely Locked Out

1. **Submit the official recovery form** from a device, browser, and Wi-Fi network you have used with that account before.
2. **Gather proof of ownership** before filing a support ticket:
   - Previous passwords you remember
   - Approximate account creation date
   - Receipts, billing invoices, or order IDs tied to the account
   - Screenshots of suspicious emails (e.g., "Your email was changed" notices with timestamps)
3. **Notify your trusted contacts** using a different channel so they ignore phishing messages, crypto links, or urgent money requests sent from your account.
4. **If financial or identity data was exposed:**
   - Freeze or monitor your credit report (where available in your region).
   - File a report with your local cybercrime authority (e.g., `cybercrime.gov.in` in India, `reportfraud.ftc.gov` in the US, `actionfraud.police.uk` in the UK).
5. **Follow up using the official ticket ID** — do not spam duplicate requests, which can reset review queues.

---

## 6. Post-Incident Prevention Checklist

- [ ] Use a **password manager** with unique passwords for every site.
- [ ] Enable **passkeys or app-based 2FA** across email, banking, social, and cloud accounts.
- [ ] Check whether your email appears in known data breaches via `haveibeenpwned.com`.
- [ ] Keep your OS, browser, and mobile apps updated automatically.
- [ ] Be cautious of urgent messages asking you to read out a one-time passcode (OTP) or install remote-support apps.

---

## 7. Common Recovery Scams to Avoid

- **Fake "Hackers for Hire" / Recovery Agents:** Anyone on social media, Telegram, or WhatsApp claiming they can hack your account back for a fee is running a scam.
- **Urgent Phishing Follow-Ups:** Scammers often send fake "Suspicious login blocked — verify now" emails after a breach. Always type the website address yourself.
- **OTP / Verification Code Requests:** Legitimate support staff will never ask for your password or 2FA/OTP code.
