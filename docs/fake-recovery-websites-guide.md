# Recovera Guide: Identifying Fake Recovery Websites

> **Scope:** How to spot phishing and "paid account recovery" scam websites, verify official domains safely, and respond immediately if you accidentally submitted details on a fake site.

---

## 1. High-Risk Red Flags

A recovery page is almost certainly fake if you see **any** of these warning signs:

- **Paid "unlock" or "hack back" services** promising guaranteed recovery for a fee, gift card, UPI transfer, or cryptocurrency.
- **Lookalike or typosquatted domains** (examples: `g00gle-support.com`, `instagram-help-center.net`, `account-recovery-login.xyz`).
- **Misleading subdomains** where the real brand appears *before* the actual domain (example: `accounts.google.com.verify-login.org` — the true domain is `verify-login.org`).
- **Requests for your current password, 2FA/OTP code, backup codes, seed phrase, or remote-access tools** (AnyDesk, TeamViewer, etc.).
- **High-pressure urgency** ("Your account will be permanently deleted in 2 hours — act now!").
- **Shortened URLs** (`bit.ly`, `tinyurl`, etc.) sent via SMS, email, WhatsApp, or social DMs.
- **Poor grammar, broken links, or missing privacy/help pages** compared to the official site.

---

## 2. How to Verify a URL Safely

1. **Read the domain from right to left.** Ignore everything after the first `/` and check the **last two parts** before it (e.g., `accounts.google.com` → root domain is `google.com`).
2. **Do not rely on the HTTPS padlock alone.** Scammers routinely get free SSL certificates, so a padlock only means the connection is encrypted — *not* that the website is legitimate.
3. **Navigate manually instead of clicking links.** Open a new tab and type the official domain directly, or use the official mobile app.
4. **Search carefully.** Paid search ads sometimes impersonate tech support — double-check the URL before clicking any "Sponsored" result.

---

## 3. Official Recovery Domains (Quick Reference)

| Service | Genuine Domain |
| --- | --- |
| **Google** | `google.com` (`accounts.google.com/signin/recovery`) |
| **Microsoft** | `live.com` / `microsoft.com` (`account.live.com/acsr`) |
| **Apple** | `apple.com` (`iforgot.apple.com`) |
| **Facebook** | `facebook.com` (`facebook.com/hacked`) |
| **Instagram** | `instagram.com` (`instagram.com/hacked`) |
| **X (Twitter)** | `x.com` (`help.x.com`) |
| **LinkedIn** | `linkedin.com` (`linkedin.com/help`) |
| **GitHub** | `github.com` (`support.github.com`) |

---

## 4. If You Already Entered Information on a Fake Site

Act within minutes from a **clean, trusted device**:

1. **Close the tab immediately** — do not submit extra verification codes or ID photos.
2. **Change the password** on the real official site right away (and on any other site where you reused it).
3. **Sign out of all active sessions** and verify recovery email, phone number, forwarding rules, and connected apps.
4. **Enable or reset 2FA / Passkeys** and regenerate backup codes.
5. **If you entered card/bank details or paid a fee:** Call your bank/card issuer immediately using the number on the back of the card to freeze the card and dispute the transaction.
6. **If you downloaded a file or installed remote-support software:** Disconnect from the internet, uninstall the app, and run a full malware scan.
7. **Report the phishing site** to Google Safe Browsing (`safebrowsing.google.com/safebrowsing/report_phish`), Microsoft (`microsoft.com/wdsi/support/report-unsafe-site`), and your local cybercrime portal.
