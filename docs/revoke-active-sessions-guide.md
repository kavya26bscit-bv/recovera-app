# Recovera Guide: Revoking Unknown Active Login Sessions

> **Scope:** Step-by-step instructions to inspect signed-in devices, kick out unauthorized or forgotten active sessions across major platforms, and stop attackers from re-entering with stolen session cookies.

---

## 1. Why Revoking Sessions Is Critical

Changing your password alone does **not** always log out an attacker who already has a valid **session cookie or refresh token** on another device. Always revoke unfamiliar (or all other) active sessions immediately during any security cleanup.

---

## 2. Step-by-Step Revocation Workflow

1. **Screenshot suspicious sessions first** (device name, browser/app, OS, IP, location, and last-active timestamp) for evidence if a hack occurred.
2. **Sign out every unknown, old, or unused device** — or use **Sign out of all other devices** when available.
3. **Change your password immediately** on the same clean device so old credentials cannot open a new session.
4. **Revoke connected OAuth apps, app passwords, and API/SSH tokens** (see [Third-Party App Access Guide](third-party-app-access-guide.md)).
5. **Confirm 2FA / Passkeys are active** and **regenerate backup codes** if they may have been viewed.
6. **Re-check the sessions list 10–15 minutes later** to confirm the unknown device does not reappear.

---

## 3. Where to Revoke Active Sessions by Platform

| Platform | Settings Path |
| --- | --- |
| **Google** | `myaccount.google.com/device-activity` → select device → **Sign out** |
| **Microsoft / Outlook** | `account.microsoft.com/security` → Advanced security options → **Sign me out** (signs out all sessions within 24 hrs) |
| **Apple Account** | `account.apple.com` → **Devices** → select device → **Remove from account** |
| **Facebook / Instagram** | Accounts Center → Password and security → **Where you're logged in** → select device → **Log out** |
| **X (Twitter)** | Settings and privacy → Security and account access → Apps and sessions → **Sessions** → Log out all other sessions |
| **LinkedIn** | Settings & Privacy → Sign in & security → **Where you're signed in** → **Sign out** |
| **WhatsApp** | Settings → **Linked devices** → tap unknown device → **Log out** |
| **Telegram** | Settings → **Devices** → **Terminate all other sessions** |
| **GitHub** | Settings → **Sessions** → **Revoke** (also inspect SSH keys & Personal Access Tokens) |

---

## 4. Don't Forget Shared & Old Devices

- [ ] Cybercafé, college lab, office, or friend's computers
- [ ] Old phones or tablets sold, traded in, or given to family
- [ ] Smart TVs, gaming consoles, or media boxes still signed into streaming/Google accounts
- [ ] Desktop mail clients or browser profiles left logged in

---

## 5. If an Unknown Session Keeps Reappearing

If a revoked device returns shortly after signing out and changing your password:

1. **Suspect malware or an infostealer** on the device you are currently using — switch to a completely separate, clean device immediately.
2. Run a full **antivirus/malware scan** and remove suspicious browser extensions or pirated software.
3. Audit **hidden persistence** (email forwarding rules, filters, OAuth grants, API/SSH keys, and recovery email/phone).
4. Re-change your password **from the clean device** and terminate all sessions again.
