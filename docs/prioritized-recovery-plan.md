# Recovera Guide: Prioritized Account Recovery Plan

> **Scope:** Time-phased action plan showing *what to recover and secure first* when multiple accounts are affected or you are overwhelmed during an incident.

---

## Priority Matrix (Recover in This Order)

| Priority | Account Tier | Why It Comes First | Target Window |
| --- | --- | --- | --- |
| **P0 — Critical** | **Primary Email & Password Manager** | Acts as the master key for resetting almost every other account | **0–30 minutes** |
| **P1 — Urgent** | **Banking, Payments & Mobile Carrier / SIM** | Direct financial risk and SMS OTP / SIM-swap exposure | **30–60 minutes** |
| **P2 — High** | **Cloud Storage, Apple/Google/Microsoft ID & Work/School** | Holds backups, device locks, identity documents, and org access | **1–4 hours** |
| **P3 — Medium** | **Social Media, Messaging & Creator/Admin Pages** | High impersonation and phishing risk to friends/followers | **Same day** |
| **P4 — Standard** | **Shopping, Streaming, Travel & Developer/Misc Sites** | Stored cards, saved addresses, and reused passwords | **24–72 hours** |

---

## Phase 1: Stop Active Damage (Minutes 0–30)

1. Move to a **clean, trusted device** before entering any password or code.
2. **Freeze affected bank cards / payment methods** if financial fraud is suspected.
3. **Secure your primary email & password manager:**
   - Change the password to a unique 14+ character passphrase.
   - Sign out all other active sessions.
   - Audit forwarding rules, filters, send-as aliases, delegated access, and OAuth apps.
   - Enable/verify **2FA or Passkey** and save offline backup codes.

---

## Phase 2: Protect Money & Phone Identity (Minutes 30–60)

1. Change passwords/PINs on **banking, UPI, wallet, and payment apps** and turn on instant transaction alerts.
2. Contact your **mobile carrier** to confirm no unauthorized SIM replacement or port-out is pending; set a **carrier account PIN**.
3. Save **evidence screenshots** (unauthorized charges, alerts, login IPs, timestamps) for bank disputes and police/cybercrime reports.

---

## Phase 3: Reclaim Core Ecosystem Accounts (Hours 1–4)

1. Recover **Google / Apple / Microsoft / cloud storage** accounts using official recovery portals (`accounts.google.com/signin/recovery`, `iforgot.apple.com`, `account.live.com/acsr`).
2. Review **device lists** (sign out lost or unknown devices; lock/wipe stolen ones via Find My Device).
3. Update **recovery email and backup phone** to verified, 2FA-protected values.
4. Notify **employer/school IT** immediately if a work or campus account was exposed.

---

## Phase 4: Contain Social & Messaging Impact (Same Day)

1. Reclaim or lock down **WhatsApp, Telegram, Instagram, Facebook, X, LinkedIn, YouTube**.
2. Review **connected apps, page admins/roles, and active sessions**; remove anything unknown.
3. **Warn contacts** via an alternate channel to ignore scam links, urgent money requests, or OTP asks sent from your profile.
4. Submit **one clear official appeal/ticket** for any disabled accounts and save the ticket ID.

---

## Phase 5: Clean Up Remaining Accounts & Harden (Days 1–3)

1. Reset passwords on **every shopping, delivery, travel, gaming, or forum account** that shared the compromised password.
2. Remove stored payment cards from accounts you rarely use and cancel unfamiliar subscriptions.
3. File official reports if money, identity docs, or extortion were involved (`cybercrime.gov.in` / `1930`, `ic3.gov`, `actionfraud.police.uk`).
4. Check breach exposure at `haveibeenpwned.com` and run the [Missing Security Steps Audit](missing-security-steps-audit.md).

---

## Tracking Table Template

Copy this table into a private note to track progress during a multi-account recovery:

| Priority | Account / Service | Status (`Locked` / `In Review` / `Recovered`) | Password Reset | 2FA Updated | Sessions Cleared | Ticket / Ref ID |
| --- | --- | --- | --- | --- | --- | --- |
| P0 | Primary Email | | ☐ | ☐ | ☐ | |
| P0 | Password Manager | | ☐ | ☐ | ☐ | |
| P1 | Bank / Payments | | ☐ | ☐ | ☐ | |
| P1 | Mobile Carrier | | ☐ | ☐ | ☐ | |
| P2 | Cloud / Device ID | | ☐ | ☐ | ☐ | |
| P3 | Social / Messaging | | ☐ | ☐ | ☐ | |
| P4 | Other Linked Sites | | ☐ | ☐ | ☐ | |
