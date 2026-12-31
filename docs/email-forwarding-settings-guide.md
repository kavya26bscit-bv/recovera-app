# Recovera Guide: Reviewing Email Forwarding & Security Settings

> **Scope:** Deep-dive inspection checklist for catching hidden email forwarding rules, stealth inbox filters, send-as/reply-to hijacks, delegation, legacy protocols, and security settings across major email providers.

---

## 1. Why Attackers Abuse Email Forwarding

Even after you reset your password, a hijacker can silently keep receiving your **password-reset emails, bank alerts, and OTP notices** through:

- **Auto-forwarding addresses** copying every incoming email to an external inbox.
- **Stealth rules/filters** that mark security emails as read, move them to Trash/Archive, or forward only messages matching words like `"password"`, `"bank"`, `"OTP"`, `"verify"`, or `"alert"`.
- **Send-as / Reply-to manipulation** so replies go to an attacker-controlled address.
- **Inbox delegation** granting another account full read/send access.
- **Legacy POP/IMAP & app passwords** bypassing newer sign-in protections.

---

## 2. Where to Check These Settings by Provider

### Gmail (Google)
1. **Forwarding & POP/IMAP:** Settings (gear icon) → *See all settings* → **Forwarding and POP/IMAP**
   - Disable forwarding to any unknown address; disable POP/IMAP if unused.
2. **Filters & Blocked Addresses:** Settings → **Filters and Blocked Addresses**
   - Delete rules that auto-forward, skip Inbox, mark as read, or delete alerts.
3. **Accounts & Import:** Settings → **Accounts and Import**
   - Inspect **Send mail as**, **Grant access to your account** (delegates), and **Check mail from other accounts**.
4. **Google Security:** `myaccount.google.com/security`
   - Check 2-Step Verification, Passkeys, App passwords, Your devices, and Recovery email/phone.

### Outlook / Hotmail (Microsoft)
1. **Forwarding:** Settings → Mail → **Forwarding** — turn off if enabled unexpectedly.
2. **Inbox Rules & Sweep:** Settings → Mail → **Rules** — remove unknown rules forwarding, moving, or deleting emails.
3. **Sync Email (POP/IMAP):** Settings → Mail → **Sync email** — verify connected accounts and protocols.
4. **Microsoft Security:** `account.microsoft.com/security` → Sign-in activity, Advanced security options, and App passwords.

### Apple iCloud Mail
1. **Forwarding:** `icloud.com/mail` → Settings (gear icon) → **Mail Forwarding** — verify the destination address or turn it off.
2. **Rules:** Settings → **Rules** — remove suspicious forwarding, trash, or move rules.
3. **Account Security:** `account.apple.com` → Sign-In and Security & Devices.

### Yahoo Mail
1. **Forwarding:** Settings → More Settings → **Mailboxes** → select your address → inspect **Forwarding**.
2. **Filters:** Settings → More Settings → **Filters** — delete suspicious rules.
3. **Account Security:** `login.yahoo.com/account/security` → check 2FA, app passwords, and recent activity.

---

## 3. Hidden Persistence Audit Checklist

- [ ] **No unknown forwarding address** configured (check *both* global forwarding and individual inbox rules).
- [ ] **No suspicious filter/rule** targeting `"password"`, `"reset"`, `"bank"`, `"card"`, `"UPI"`, `"OTP"`, `"security"`, or `"invoice"`.
- [ ] **No unexpected Reply-To or Send-As alias.**
- [ ] **No unauthorized delegated inbox users / shared mailboxes.**
- [ ] **Unused app passwords deleted** and **POP/IMAP disabled** if not needed.
- [ ] **No unrecognized OAuth / third-party mail clients** connected.
- [ ] **Recovery email & recovery phone verified** as yours.
- [ ] **All other active sessions signed out** and **2FA / Passkey active** with offline backup codes.

---

## 4. If You Found an Unauthorized Forwarding Rule or Filter

1. **Screenshot it first** (shows the attacker's destination email address for your incident report).
2. **Delete the rule and disable forwarding immediately.**
3. **Check Trash, Archive, and Sent folders** for missed security alerts, password resets, or emails sent from your account.
4. **Reset your email password**, **sign out all other devices**, and **change passwords on linked banking/social accounts** whose reset emails could have been intercepted.
5. Notify your bank/services immediately if financial or account-change notices were hidden or forwarded.
