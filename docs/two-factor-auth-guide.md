# Recovera Guide: Enabling Two-Factor Authentication (2FA)

> **Scope:** Step-by-step guide to choosing the strongest 2FA method, enabling it across major accounts, storing backup recovery codes safely, and recovering if you lose your 2FA device.

---

## 1. Choose the Strongest 2FA Method Available

Not all second factors offer the same protection. Use the highest option supported by each service:

| Priority | Method | Security Level | Notes |
| --- | --- | --- | --- |
| **1 (Best)** | **Passkey / Hardware Security Key** | Very High | Phishing-resistant; tied to your device or physical USB/NFC key |
| **2 (Strong)** | **Authenticator App (TOTP)** | High | Generates 6-digit codes offline (e.g., Google Authenticator, Microsoft Authenticator, Authy, 1Password, Bitwarden) |
| **3 (Moderate)** | **Device Sign-In Prompt** | Medium–High | Watch out for **MFA fatigue** — never approve a prompt you did not trigger |
| **4 (Fallback)** | **SMS / Voice OTP** | Basic | Better than nothing, but vulnerable to SIM-swap attacks |

---

## 2. Step-by-Step Setup (Authenticator App)

1. Install a reputable authenticator app on your primary phone from the official App Store / Play Store.
2. On a trusted device, open the target account's **Security / Two-Factor Authentication** settings (see Section 3).
3. Select **Turn on 2FA** → choose **Authenticator app**.
4. Scan the displayed **QR code** (or manually enter the setup key if scanning isn't available).
5. Enter the **6-digit code** shown in the app to confirm pairing.
6. **Immediately save the backup / recovery codes** offline before closing the setup screen.
7. Optionally add a **second factor** (like a passkey or hardware key) so you are never locked out if one device fails.

---

## 3. Where to Enable 2FA on Major Platforms

| Platform | Settings Path |
| --- | --- |
| **Google** | `myaccount.google.com/security` → How you sign in to Google → 2-Step Verification / Passkeys |
| **Microsoft / Outlook** | `account.microsoft.com/security` → Advanced security options → Two-step verification |
| **Apple Account** | `account.apple.com` → Sign-In and Security → Two-Factor Authentication |
| **Facebook / Instagram** | Accounts Center → Password and security → Two-factor authentication |
| **X (Twitter)** | Settings and privacy → Security and account access → Security → Two-factor authentication |
| **LinkedIn** | Settings & Privacy → Sign in & security → Two-step verification |
| **GitHub** | Settings → Password and authentication → Two-factor authentication |
| **Banking / Payments** | Official bank app → Security / Login Settings (confirm SMS/app-based alerts are active) |

---

## 4. Backup Codes Best Practices

- [ ] Store backup codes **offline** (printed copy in a locked drawer) or in an encrypted password manager separate from the account itself.
- [ ] **Never save unencrypted screenshots** of QR setup keys or backup codes in shared albums or public cloud folders.
- [ ] **Regenerate backup codes** immediately if you suspect they were exposed or after running low on unused codes.
- [ ] Remember: **each backup code usually works only once.**

---

## 5. If You Lose Your 2FA Device

1. Sign in using a **saved backup code** or an alternate factor (such as a backup security key or trusted session).
2. Remove the lost phone/authenticator entry from your account's 2FA settings.
3. Pair your new device and **regenerate fresh backup codes**.
4. If you have no backup factor left, use the platform's **official account recovery flow** from a previously recognized device and network.
5. **Never share a 2FA code** with anyone over chat, phone, or email — legitimate support teams never ask for it.
