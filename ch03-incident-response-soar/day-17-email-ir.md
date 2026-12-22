# Day 17 — Email & Collaboration IR (Defender for Office 365 & Attack Disruption)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 16](./day-16-endpoint-ir.md) · [🧪 Today's Lab](./labs/day-17-lab-email-ir.md) · [Next: Day 18 →](./day-18-identity-ir.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-17-email-ir.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

When a phishing campaign hits **50 mailboxes**, manual single-user cleanup loses the race. **MDO (Defender for Office 365)** gives you bulk hunting, remediation, and **Automatic Attack Disruption**:

- **Threat Explorer (Plan 2):** Search emails by sender, domain, URL, attachment hash, or `NetworkMessageId`. See who **received**, **opened**, or **clicked**!
- **Email Cluster:** Groups similar phishing messages together for bulk action.
- **ZAP (Zero-hour Auto Purge):** Automatically removes newly-identified malware/phishing/high-confidence spam **already delivered** to mailboxes (up to ~48h retroactively!).
- **Soft-Delete vs Hard-Delete:**
  - **Soft-delete:** Moves email to **Recoverable Items → Deletions** (user can't see it; admins can still recover/eDiscover!).
  - **Hard-delete:** Moves to **Purges** (permanent from standard mailbox view — use carefully!).
- **Automatic Attack Disruption (Defender XDR):** Uses AI/high-confidence XDR correlation (e.g., BEC, human-operated ransomware) to **automatically contain compromised users/devices** in real time while SOC wakes up!

```mermaid
flowchart LR
    P["Phishing Campaign\n(50 Mailboxes)"] --> TE["Threat Explorer\n(Pivot: Sender / URL / SHA256)"]
    TE --> CL["Email Cluster\n(Check URL Clicks!)"]
    CL --> REM["Bulk Remediate:\nSoft-Delete (Preferred)\nor Hard-Delete"]
    CL --> BL["Submit False Negative +\nTenant Allow/Block List"]
    CL --> ID["Reset Creds / Revoke Tokens\nfor Users Who CLICKED!"]
```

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
- **Soft-delete** moves messages to **Recoverable Items** (safer for evidence/legal holds); **Hard-delete** purges permanently.
- Deleting the phishing email **does NOT undo a credential theft**! Check **`UrlClickEvents`** in KQL (or Threat Explorer click tab) to find *who clicked*, then revoke sessions & reset passwords!
- **Automatic Attack Disruption** protects against fast-moving threats like **BEC** and **human-operated ransomware** by auto-disabling/containing compromised accounts and devices.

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
