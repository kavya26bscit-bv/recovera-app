# Recovera Guide: Checking Unauthorized Third-Party App Access

> **Scope:** How to audit OAuth grants, connected websites, app passwords, API/SSH tokens, and browser extensions — and revoke risky permissions without breaking essential tools.

---

## 1. Why Third-Party App Access Matters

Attackers often skip stealing your password and instead trick you into approving a malicious **OAuth app** ("Sign in with Google/Microsoft/GitHub") or browser extension. Even **after** you change your password, a revoked-never token can keep reading emails, sending spam, or accessing files.

---

## 2. Where to Audit Connected Apps & Tokens

| Platform | Settings Path |
| --- | --- |
| **Google** | `myaccount.google.com/connections` (Third-party apps & services) |
| **Microsoft / Outlook** | `account.live.com/consent/Manage` (Apps and services with access) |
| **Apple Account** | `account.apple.com` → Sign-In and Security → Sign in with Apple |
| **Facebook / Instagram** | Settings → Apps and websites (and Business integrations) |
| **X (Twitter)** | Settings and privacy → Security and account access → Apps and sessions → Connected apps |
| **LinkedIn** | Settings & Privacy → Data privacy → Permitted services |
| **GitHub** | Settings → Applications (Authorized OAuth / GitHub Apps) & Developer settings (Personal Access Tokens) |

---

## 3. Red Flags: What to Revoke Immediately

Remove any connected app, extension, or token if it shows **any** of these signs:

- **You don't recognize the name** or haven't used it in the last 3–6 months.
- **Excessive permissions** (e.g., a simple quiz or photo editor asking for *Read/Send Email*, *Manage Drive*, or *Full Repository Write*).
- **Generic or misspelled developer names** and missing privacy policy links.
- **Unexpected "app passwords"** or legacy SMTP/IMAP grants you didn't set up.
- **Browser extensions** asking to "Read and change all your data on all websites" that you don't actively need.

---

## 4. Step-by-Step Cleanup Checklist

1. Open each platform's **Connected Apps / Authorized Applications** page from the table above.
2. Sort or scan for **high-privilege scopes** first (email, files/drive, contacts, payments, admin, repo write).
3. Click **Remove Access / Revoke** on every unfamiliar, outdated, or overly broad app.
4. Check **Developer / Security** areas (if applicable):
   - Delete unused **app passwords**
   - Revoke leaked or stale **Personal Access Tokens (PATs), API keys, and SSH keys**
5. Audit **browser extensions** (`chrome://extensions`, `edge://extensions`, `about:addons`) and remove anything unfamiliar or unused.
6. Audit **mobile app permissions** (Settings → Apps → Permissions) for SMS, Contacts, Files, Accessibility, and Location.
7. If you found a clearly **malicious** app with inbox or file access, also **change your password**, **sign out all active sessions**, and check email forwarding rules/filters.

---

## 5. Safe Practices Going Forward

- [ ] Read the **permission consent screen** before clicking *Allow* — deny apps asking for more than they need.
- [ ] Avoid third-party "follower tracker", "who viewed my profile", or free "AI unlock" apps requiring social/email login.
- [ ] Schedule a quick **5-minute app-access audit every 3 months** across your email and social accounts.
