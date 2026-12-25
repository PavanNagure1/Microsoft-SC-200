# Day 18 — Identity & Cloud App IR (Entra ID Protection, Defender for Identity, Cloud Apps)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 17](./day-17-email-ir.md) · [🧪 Today's Lab](./labs/day-18-lab-identity-ir.md) · [Next: Day 19 →](./day-19-cloud-purview-ir.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-18-identity-ir.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 18.1 The 3 Microsoft Identity Defense Layers
Modern attackers bypass firewalls by stealing **valid credentials, session cookies, or OAuth tokens**! Know which tool detects each identity attack surface:

| Layer | Tool | What It Monitors | Signature Attacks Caught |
| --- | --- | --- | --- |
| **Cloud Identity** | **Microsoft Entra ID Protection** | Cloud sign-ins & user accounts (`SigninLogs`, `AADRiskyUsers`) | Leaked credentials, **Password spray**, **Anomalous token / AiTM replay**, Anonymous IP, Unfamiliar sign-in properties, Malware-linked IP |
| **On-Prem Active Directory** | **Microsoft Defender for Identity (MDI)** | Sensors installed **on Domain Controllers / AD FS / AD CS** | **Kerberoasting**, **AS-REP Roasting**, **Pass-the-Hash**, **Pass-the-Ticket**, **Overpass-the-Hash**, **Golden Ticket**, **DCSync**, LDAP/SMB recon, **AD CS certificate abuse** |
| **SaaS & OAuth Apps** | **Microsoft Defender for Cloud Apps (MDCA)** | Connected SaaS APIs + Conditional Access proxy (`CloudAppEvents`) | **Impossible travel**, **Malicious/Illicit OAuth app consent**, mass SharePoint/Box downloads, **suspicious inbox forwarding rules** |

### 18.2 Entra ID Protection: Risky Users vs Risky Sign-Ins
- **User Risk (High / Medium / Low):** Probability that the **identity/credential itself** is compromised (e.g., credentials leaked on the dark web!).
  - **Remediation Actions:** **Confirm user compromised** (forces User Risk = **High**, triggering Conditional Access!) · **Dismiss user risk** (false positive) · **Require secure password change**!
- **Sign-in Risk (High / Medium / Low):** Probability that **this specific login attempt** isn't the real user (e.g., anonymous VPN IP or impossible travel!).
  - **Remediation Actions:** **Confirm sign-in compromised** · **Confirm sign-in safe** (trains ML!) · Conditional Access automatically challenges with **MFA**!

> **Conditional Access Risk Policies (Best Practice):**
> - **User Risk = High** → *Require password change + MFA* (note: requires **Entra ID P2**!)
> - **Sign-in Risk = Medium/High** → *Require MFA*

### 18.3 Why "Just Reset the Password" Fails Against Token Theft (CRITICAL!)
In an **Adversary-in-the-Middle (AiTM)** phishing attack, the attacker proxies the user's real login **and MFA prompt**, stealing the **session cookie / refresh token**!
- **Even if you reset the password**, existing **OAuth refresh tokens / session cookies can remain valid for hours or days**!
- **Complete Token-Theft Containment Order (Memorize This!):**
  1. **Confirm user compromised** *(raises risk to High in Entra ID Protection → triggers CA!)*
  2. **Revoke sign-in sessions** *(invalidates active refresh tokens immediately!)* — OR **Disable account** for active breaches!
  3. **Reset password** *(temporary strong password or out-of-band verified reset!)*
  4. **Inspect & delete rogue MFA methods** *(Entra → User → Authentication methods — attackers love adding their own Authenticator app/phone number!)*
  5. **Inspect & ban rogue OAuth apps** *(Enterprise Applications / MDCA → OAuth apps — revoke consent for suspicious `Mail.ReadWrite` / `Files.ReadWrite.All` grants!)*
  6. **Remove malicious Exchange inbox rules** *(forwarding to external Gmail, moving `"invoice"` / `"wire"` / `"security"` emails to RSS Feeds or Deleted Items!)*
  7. **Hunt `AuditLogs` / `CloudAppEvents` / `OfficeActivity`** to confirm what the attacker read, sent, or downloaded!

### 18.4 Common On-Prem AD Attacks Caught by MDI (Quick Exam Decoder)
| Attack Name | Plain-English Meaning |
| --- | --- |
| **Kerberoasting** | Requests Kerberos service tickets (TGS) for SPN accounts to crack service passwords offline |
| **Pass-the-Hash (PtH)** | Authenticates using a stolen **NTLM password hash** without ever cracking the plaintext password |
| **Pass-the-Ticket (PtT)** | Steals a valid **Kerberos ticket (TGT/TGS)** from memory (`lsass.exe`) to impersonate a user |
| **Golden Ticket** | Forges Kerberos TGTs using stolen **`krbtgt`** account hash (near-god-mode AD persistence! Requires **double `krbtgt` reset!**) |
| **DCSync** | Abuses directory replication rights to pull password hashes straight from a Domain Controller! |

### 18.5 Token-Theft & OAuth Attack Chain Diagram

```mermaid
flowchart LR
    T["1. AiTM Phishing /\nSession Cookie Stolen"] --> S["2. Impossible Travel\n(Tor / Anonymous VPN IP,\nMFA Already Satisfied!)"]
    S --> P["3. Persistence Trifecta:\n• Rogue MFA Method\n• OAuth App Consent\n• Hidden Inbox Rule"]
    P --> C1["Contain: Confirm Compromised\n+ Revoke Sign-In Sessions"]
    C1 --> C2["Eradicate: Reset Password +\nRemove Rogue MFA & Inbox Rules"]
    C2 --> C3["Ban OAuth App in MDCA /\nEntra Enterprise Apps"]
```

### 18.6 Common Exam Traps
- **Trap 1:** Choosing **"Reset password only"** for a stolen session cookie / AiTM token → **MUST ALSO click `Revoke sign-in sessions`!**
- **Trap 2:** Forgetting **OAuth app persistence** — even after disabling/resetting the password, an approved high-privilege app with `offline_access` or application permissions can keep reading mail/files!
- **Trap 3:** Handling a **Golden Ticket** with a single password reset → **`krbtgt` must be reset TWICE** (with replication wait between resets, ~10+ hours)!
- **Trap 4:** Trying to use **Defender for Endpoint** sensors to detect **DCSync / Golden Ticket** on Domain Controllers instead of **Defender for Identity (MDI)**!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch an **impossible-travel + token-theft attack chain** and highlight the **exact moment** where resetting only the password fails.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 18 Lab — Compromised Token, OAuth App & VIP Lockout →](./labs/day-18-lab-identity-ir.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Entra ID Protection** = cloud identity risk (P2 for automated risk-based CA); **MDI** = on-prem AD/AD FS/AD CS attacks; **MDCA** = SaaS/OAuth/shadow IT.
- **Token Theft:** `Confirm compromised` → **`Revoke sessions`** → `Reset password` → remove **rogue MFA + OAuth apps + inbox rules**!
- **Golden Ticket** recovery = **reset `krbtgt` twice**.

### Verified Official Microsoft Learn Links
- [Microsoft Entra ID Protection Documentation](https://learn.microsoft.com/en-us/entra/id-protection/)
- [Microsoft Defender for Identity Documentation](https://learn.microsoft.com/en-us/defender-for-identity/)
- [Microsoft Defender for Cloud Apps Documentation](https://learn.microsoft.com/en-us/defender-cloud-apps/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch03-incident-response-soar/day-18-identity-ir.md ch03-incident-response-soar/labs/day-18-lab-identity-ir.md weekly-scores.md
git commit -m "day-18: complete identity and OAuth app IR lab"
git push
```

- [ ] Move to **[Day 19 Notes →](./day-19-cloud-purview-ir.md)**
