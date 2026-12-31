# Recovera Guide: Saving Account Backup Codes Safely

> **Scope:** Best practices for generating, labeling, storing, rotating, and using single-use 2FA backup / recovery codes so you can recover locked accounts without exposing them.

---

## 1. What Backup Codes Are (and Why They Matter)

Backup codes (also called **recovery codes**) are a set of **single-use codes** generated when you enable Two-Factor Authentication (2FA). If your phone is lost, broken, wiped, or has no SMS signal, these codes are often your **only fast way back into the account**.

> **Treat them like spare house keys + passwords combined.** Anyone who gets an unused backup code and your password can bypass 2FA and log in.

---

## 2. Best Ways to Store Backup Codes

Pick **at least two** safe options — ideally one **offline** and one **encrypted digital**:

| Method | Safety | Best Practice |
| --- | --- | --- |
| **Printed copy in a locked drawer / safe** *(Offline)* | Very High | Keep away from moisture, heat, and casual visitors; label with service + date |
| **Encrypted password manager** *(Different account)* | High | Store in a secure note inside Bitwarden, 1Password, or KeePass — **never** inside the exact account the codes protect |
| **Encrypted USB drive** *(Offline backup)* | High | Use OS-level encryption (BitLocker / VeraCrypt / encrypted disk image) and store safely |
| **Trusted emergency contact** *(Sealed envelope)* | Moderate–High | Seal in an opaque envelope for family emergency access only if appropriate |

---

## 3. Places You Should NEVER Store Backup Codes

- ❌ **Plain text files** on your Desktop, Downloads, or Google Drive / OneDrive root folder
- ❌ **Inside the same email account** they unlock (e.g., emailing codes to yourself or saving in Drafts)
- ❌ **Unencrypted screenshots** in your phone's camera roll or cloud-synced photo library
- ❌ **Chat apps / "Saved Messages"** (WhatsApp, Telegram, Discord, Slack)
- ❌ **Public or shared notes, spreadsheets, or Git repositories**

---

## 4. Safe Labeling & Rotation Habits

- [ ] Label each set clearly with: **Service name**, **account email/username**, **date generated**, and a checkbox beside each code to cross off after use.
- [ ] **Never save a Google backup code inside Google Drive** without separate offline/encrypted storage.
- [ ] **Use a code only on the official domain** after verifying the URL carefully.
- [ ] **Regenerate fresh codes immediately** if:
  - You only have **2–3 unused codes** left
  - You suspect a file, screenshot, or drawer may have been viewed or stolen
  - You recovered from a hack or malware incident (regenerating instantly invalidates the old set)
- [ ] **Shred or securely delete old sets** after generating a new batch so you don't confuse valid and expired codes.

---

## 5. Offline Backup Code Tracking Card (Printable Template)

```text
Service:   ___________________________
Account:   ___________________________
Generated: ____ / ____ / ________

[ ] ____-____    [ ] ____-____
[ ] ____-____    [ ] ____-____
[ ] ____-____    [ ] ____-____
[ ] ____-____    [ ] ____-____
[ ] ____-____    [ ] ____-____

Store offline in a secure location. Cross off each code immediately after use.
```
