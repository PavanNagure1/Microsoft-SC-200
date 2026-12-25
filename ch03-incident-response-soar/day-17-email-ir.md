# Day 17 — Email & Collaboration IR (Defender for Office 365 & Attack Disruption)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 16](./day-16-endpoint-ir.md) · [🧪 Today's Lab](./labs/day-17-lab-email-ir.md) · [Next: Day 18 →](./day-18-identity-ir.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-17-email-ir.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 17.1 Threat Explorer (MDO Plan 2) — Hunting Email Campaigns Fast
When phishing hits **50 (or 5,000!) mailboxes**, **Threat Explorer** (`security.microsoft.com` → **Email & collaboration → Explorer**) lets you pivot instantly across **30 days** of mail telemetry:
- **Filter Tabs:** *All email*, *Malware*, *Phish*, *URL clicks*, *Top targeted users*, *Campaigns*.
- **Pivot Keys:** `NetworkMessageId`, `Sender address/domain`, `Sender IP`, `Reply-to`, `Subject`, `URL`, `Attachment SHA256`, `Delivery location` (`Inbox`, `Junk`, `Quarantine`, `Deleted`).
- **Campaign View:** Automatically clusters visually/structurally similar phishing waves across the tenant so you remediate **the entire wave in one action**!
- *(Note: **Real-time detections** is the lighter view in **MDO Plan 1** — **Threat Explorer + AIR + Attack Simulation** require **MDO Plan 2**!)*

### 17.2 Soft-Delete vs Hard-Delete vs Move to Quarantine/Junk
When you select an email cluster → **Take action → Remediate**:

| Action | Where the Email Goes | User Can See It? | Admin Can Recover / eDiscover? | Best Use Case |
| --- | --- | :---: | :---: | --- |
| **Soft-delete** *(Recommended Default!)* | **Recoverable Items → Deletions** | ❌ Hidden | ✅ **Yes!** (Legal Hold / eDiscovery safe!) | Standard phishing / malware cleanup |
| **Hard-delete** | **Recoverable Items → Purges** | ❌ Hidden | ❌ Purged from standard recovery (only Litigation Hold/Single Item Recovery keeps copy briefly) | Extreme permanent removal after legal approval |
| **Move to Junk / Deleted Items** | User's Junk or Deleted folder | ⚠️ Visible! | ✅ Yes | Low-confidence / user-reversible cleanup |
| **Quarantine** | Microsoft 365 Quarantine portal | ❌ Hidden | ✅ Admin review/release | Suspicious messages awaiting verdict |

### 17.3 ZAP (Zero-hour Auto Purge)
**ZAP** is Microsoft's automated retroactive email broom! If an email looked clean at delivery time (`09:00`), and Microsoft's cloud updates its spam/phish/malware signature at `11:00`:
- ZAP **automatically hunts and moves the already-delivered message** out of users' inboxes (retroactively up to **~48 hours** for **Malware, High-Confidence Phish, and High-Confidence Spam**!).
- **Important Limit:** ZAP works on **Exchange Online cloud mailboxes** (unread *and* read messages!) — it does **NOT** stop clicks that *already happened* before purge, nor does it clean messages forwarded outside Exchange Online!

### 17.4 Automatic Attack Disruption (Defender XDR Flagship Feature!)
**Automatic Attack Disruption** runs natively inside Defender XDR using high-confidence cross-product correlation (MDO + MDE + MDI + MDCA + Entra ID):
- **What It Targets:** Fast-moving, high-impact attacks like **Business Email Compromise (BEC)**, **Human-Operated Ransomware**, and **Adversary-in-the-Middle (AiTM) phishing**.
- **What It Automatically Does (Before SOC Wakes Up!):**
  - **Contains compromised devices** (blocks outbound/inbound SMB, RPC, RDP lateral movement at the OS level — *even more surgical than full isolation!*).
  - **Disables compromised Entra ID / Active Directory accounts** (stops attacker mid-BEC!).
  - **Revokes sessions & blocks malicious email sending**!
- **Analyst Action:** Review the disrupted incident, verify scope, clean persistence, then explicitly **Re-enable user / Release containment** once clean!

### 17.5 Microsoft Submissions & Tenant Allow/Block Lists (TABL)
Whenever a phishing email slips through (a **False Negative**):
1. **Remediate** (Soft-delete cluster).
2. **Submit to Microsoft** (**Actions & submissions → Submissions**) so global filters learn & retrain!
3. **Block** the exact sender/domain/URL/hash in **Tenant Allow/Block Lists** (with an expiration date!) for immediate tenant-wide protection.
4. **HUNT `UrlClickEvents`!** Deleting an email **NEVER undoes a stolen password or session cookie!** Anyone with `IsClickedThrough == true` needs **immediate identity containment** (Day 18!).

### 17.6 Email IR Workflow Diagram

```mermaid
flowchart LR
    P["Phishing Campaign\n(50 Mailboxes)"] --> TE["Threat Explorer\n(Pivot: Sender / URL / SHA256)"]
    TE --> CL["Email Cluster +\nCheck UrlClickEvents!"]
    CL --> REM["Bulk Remediate:\nSoft-Delete (Preferred)\nor Hard-Delete"]
    CL --> SUB["Submit False Negative\n+ Block in TABL"]
    CL --> ID["Clicked Users →\nRevoke Sessions + Reset Password\n+ Check Inbox Rules / OAuth!"]
    CL --> FWD["Check Internal Forwards &\nMicrosoft Teams Shares!"]
```

### 17.7 Common Exam Traps
- **Trap 1:** Stopping after **Soft-deleting** the phishing email — **forgetting to check `UrlClickEvents`**, revoke clicked users' sessions, and inspect **internal forwards / Teams links / inbox rules**!
- **Trap 2:** Picking **Hard-delete** when the scenario mentions **litigation hold / eDiscovery / forensic preservation** → pick **Soft-delete**!
- **Trap 3:** Thinking **Threat Explorer** is included in **MDO Plan 1** → Threat Explorer & Automated Investigation require **MDO Plan 2**!
- **Trap 4:** Assuming **ZAP** protects users who **already clicked** the link before signatures updated!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Draw how a **single phishing link** spreads across **50 mailboxes** (e.g., initial blast + internal forwards + reply-all) and where you must hunt to catch *every* copy.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 17 Lab — Threat Explorer, ZAP & Containment Gap →](./labs/day-17-lab-email-ir.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Soft-delete** = Recoverable Items (`Deletions`, legal-hold friendly); **Hard-delete** = `Purges`.
- **ZAP** retroactively purges newly classified malware/phish/spam from Exchange Online mailboxes (**~48h window**).
- **Email deletion ≠ Credential remediation:** Always pivot to **`UrlClickEvents`** → revoke tokens + reset password + inspect inbox rules/OAuth/forwards!
- **Automatic Attack Disruption** auto-contains high-confidence **BEC** & **ransomware** in real time.

### Verified Official Microsoft Learn Links
- [Microsoft Defender for Office 365 Documentation](https://learn.microsoft.com/en-us/defender-office-365/)
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch03-incident-response-soar/day-17-email-ir.md ch03-incident-response-soar/labs/day-17-lab-email-ir.md weekly-scores.md
git commit -m "day-17: complete MDO email IR and attack disruption lab"
git push
```

- [ ] Move to **[Day 18 Notes →](./day-18-identity-ir.md)**
