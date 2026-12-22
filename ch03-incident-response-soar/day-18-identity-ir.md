# Day 18 — Identity & Cloud App IR (Entra ID Protection, Defender for Identity, Cloud Apps)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 17](./day-17-email-ir.md) · [🧪 Today's Lab](./labs/day-18-lab-identity-ir.md) · [Next: Day 19 →](./day-19-cloud-purview-ir.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-18-identity-ir.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

Today, attackers **don't break in — they log in**! SC-200 heavily tests identity containment across **Entra ID Protection**, **Defender for Identity (MDI)**, and **Defender for Cloud Apps (MDCA)**.

### Three Identity Layers
- **Entra ID Protection (Cloud Identity):** Tracks **Risky Users** & **Risky Sign-ins** (leaked credentials, unfamiliar sign-in properties, anomalous token, password spray). Automated Conditional Access risk policies can force **MFA** or **password change**.
- **Defender for Identity (On-Prem AD / ADFS):** Detects **Kerberoasting**, **Pass-the-Hash**, **Pass-the-Ticket**, **Golden Ticket**, **DCSync**, and LDAP recon via sensors on Domain Controllers!
- **Defender for Cloud Apps (SaaS & OAuth):** Detects **impossible travel**, **malicious OAuth app consent**, mass downloads, and **suspicious inbox forwarding rules**.

### Token-Theft Containment Order (CRITICAL!)
> **Exam Trap:** Resetting a password alone **does NOT kill an already-issued session cookie / refresh token!** Always **Revoke Sign-in Sessions** (AND **Confirm User Compromised**) + reset password + inspect registered MFA methods & OAuth apps!

```mermaid
flowchart LR
    T["1. Phished Cred /\nSession Cookie Stolen"] --> S["2. Impossible Travel\n(Anonymous IP / Foreign Country)"]
    S --> M["3. Attacker Registers\nRogue MFA + OAuth App"]
    M --> C1["Contain: Confirm Compromised\n+ Revoke Sessions"]
    C1 --> C2["Reset Password +\nRemove Rogue MFA/Rules"]
    C2 --> C3["Ban OAuth App in MDCA /\nEnterprise Apps"]
```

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
- **Confirm user compromised** sets user risk to **High** in Entra ID Protection → triggers automated Conditional Access policies!
- **Revoke sessions** invalidates active refresh tokens; **disable account** stops everything immediately for active breaches.
- Never forget **post-compromise persistence checks:** **rogue MFA methods**, **inbox forwarding rules**, and **malicious OAuth app grants**.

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
