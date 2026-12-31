# Recovera Guide: Recovering Access Without Your Old Phone

> **Scope:** Step-by-step options for signing in and recovering accounts when you lost, broke, sold, or replaced your old phone (and no longer have its SMS SIM or authenticator app).

---

## 1. Check Every Alternate Access Option First

Before starting a full recovery request, check whether you still have any of these:

- [ ] **Already signed-in device** (laptop browser, tablet, desktop app, or smart TV) — open security settings there to add your new phone first.
- [ ] **Offline backup / recovery codes** (printed sheet or saved in a separate password manager).
- [ ] **Cloud-synced authenticator or passkeys** (Google Password Manager, iCloud Keychain, Bitwarden, 1Password, Microsoft Authenticator cloud backup, or Authy).
- [ ] **Replacement SIM with the same phone number** from your mobile carrier (keeps SMS fallback working if you lost the device but kept the number).
- [ ] **Secondary 2FA method** (backup email, security key, or trusted device prompt).

---

## 2. Step-by-Step Recovery Without the Old Phone

1. **Try signing in from a familiar device, browser, and Wi-Fi network** you used previously with the account.
2. When prompted for the old phone/code, select **"Try another way"** / **"I don't have my phone"** / **"Use a backup code"**.
3. Use a verified **recovery email**, **backup code**, or **passkey** to complete sign-in.
4. Once inside, **update in this exact order:**
   - Add and verify your **new phone / authenticator app**.
   - Remove the **old lost phone** from trusted devices and 2FA methods.
   - Generate **fresh backup recovery codes** and store them offline.
   - Sign out of the lost device's active session.
5. **If your phone was lost or stolen:** Also trigger **Find My Device / Find My iPhone** to lock or erase it remotely, and ask your carrier to suspend/replace the SIM.

---

## 3. If You Have NO Backup Methods Left

| Platform | Where to Start Official Recovery |
| --- | --- |
| **Google** | `accounts.google.com/signin/recovery` → choose "Try another way" |
| **Microsoft** | `account.live.com/acsr` (account recovery form) |
| **Apple** | `iforgot.apple.com` (account recovery — may involve a security waiting period) |
| **Facebook / Instagram** | Official app/site login → "Need another way to authenticate?" → ID/video verification if offered |
| **X (Twitter)** | `help.x.com` → account access / lost 2FA support request |
| **GitHub** | `support.github.com` → 2FA lockout (note: recovery requires valid backup codes, passkey, or previously configured SSH/recovery token) |

---

## 4. Prevent This Lockout Next Time

- [ ] Always keep **at least two 2FA methods** enabled (e.g., authenticator app + offline backup codes or hardware key).
- [ ] Turn on **encrypted cloud sync** for passkeys/authenticator if supported and protected by a strong master password.
- [ ] **Before selling, trading in, or resetting an old phone:** transfer your authenticator app, update banking/UPI apps, verify your new phone works, and sign out all accounts on the old device.
