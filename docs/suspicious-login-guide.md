# Recovera Guide: Checking Suspicious Login Activities

> **Scope:** How to inspect sign-in history across major accounts, distinguish real intrusions from harmless VPN/carrier changes, and respond quickly when you spot unauthorized activity.

---

## 1. Red Flags to Look For

When reviewing your login history or security alerts, treat these as **high-priority warning signs**:

- **Unfamiliar location or impossible travel** (e.g., a sign-in from another country minutes after your own login).
- **Unknown device, browser, or OS** (e.g., Linux or Windows desktop when you only use an iPhone).
- **Logins at unusual hours** while you were asleep or offline.
- **Repeated failed login attempts or password-reset requests** you did not trigger.
- **Unexpected 2FA/push approval prompts** (MFA fatigue attack).
- **Sudden sign-out** or changes to email, phone number, forwarding rules, or app permissions.

### Common False Positives (Check Before Panicking)
- A **VPN, proxy, or corporate network** showing another city or country.
- **Mobile data carrier routing**, which often maps IPs to a regional hub city.
- A **new browser version or private tab** registering as a fresh device.

---

## 2. Where to Check Login Activity & Active Sessions

| Platform | Settings Path |
| --- | --- |
| **Google** | `myaccount.google.com/security` → Your devices / Recent security activity |
| **Microsoft / Outlook** | `account.microsoft.com/security` → View my sign-in activity |
| **Apple Account** | `account.apple.com` → Devices |
| **Facebook / Instagram** | Accounts Center → Password and security → Where you're logged in |
| **X (Twitter)** | Settings and privacy → Security and account access → Apps and sessions |
| **LinkedIn** | Settings & Privacy → Sign in & security → Where you're signed in |
| **GitHub** | Settings → Sessions & Security log |
| **Banking / Payments** | Official bank app → Security / Login history / Card alerts |

---

## 3. Step-by-Step Response to a Confirmed Intrusion

1. **Save evidence first.** Take a quick screenshot of the suspicious timestamp, device name, IP address, and location (useful for support tickets or cybercrime reports).
2. **Sign out the unfamiliar device / all active sessions** immediately.
3. **Change your password** from a clean, trusted device to a unique 14+ character password.
4. **Check for attacker persistence:**
   - Recovery email and phone number
   - Auto-forwarding rules and hidden email filters
   - Connected third-party apps (OAuth grants), app passwords, and API/SSH keys
5. **Confirm 2FA / Passkeys are enabled** and **regenerate backup codes** if they may have been viewed.
6. **Review account actions** (sent emails/DMs, posts, purchases, billing methods, cloud resources) for damage.
7. **Scan your device for malware** if the login came from an app or browser you actually use.

---

## 4. Ongoing Monitoring Checklist

- [ ] Keep **new-login email and push alerts** turned on for every critical account.
- [ ] Run a quick **active-devices audit** every 1–3 months and remove old phones/browsers you no longer use.
- [ ] Never click links inside unexpected "Unusual sign-in detected" emails — open the official app or type the URL directly to check.
- [ ] If your credentials appeared in a breach (`haveibeenpwned.com`), rotate reused passwords across other sites right away.
