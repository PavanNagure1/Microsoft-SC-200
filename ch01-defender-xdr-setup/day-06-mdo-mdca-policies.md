# Day 6 — Defender for Office 365 & Defender for Cloud Apps Policies

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 5](./day-05-air-action-center.md) · [🧪 Today's Lab](./labs/day-06-lab-mdo-mdca-policies.md) · [Next: Day 7 →](./day-07-ch01-lab.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-06-mdo-mdca-policies.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

Two massive initial-access vectors sit outside the endpoint OS: **email/collaboration (MDO)** and **SaaS/shadow IT (MDCA)**.

### Microsoft Defender for Office 365 (MDO) Core Policies
- **Anti-Phishing:** Impersonation protection (users & domains), **Mailbox intelligence**, **Spoof intelligence** (checks SPF/DKIM/DMARC).
- **Safe Links:** Rewrites URLs and checks **time-of-click** across Email, Teams, and Office apps.
- **Safe Attachments:** Detonates unknown attachments in a virtual sandbox (**Dynamic Delivery** delivers body while scanning attachment!).
- **Preset Security Policies:** **Standard** vs **Strict** baseline (always check precedence: Preset > Custom policies!).

### Microsoft Defender for Cloud Apps (MDCA) Core Policies
- **Cloud Discovery / Shadow IT:** Finds unsanctioned SaaS apps from firewall/proxy/MDE logs; **Sanctioned vs Unsanctioned** app tags block access via MDE Network Protection.
- **Activity Policy:** Alerts on suspicious actions (mass download, impossible travel, inbox forwarding rule).
- **Anomaly Detection Policy:** Built-in ML (impossible travel, suspicious OAuth app, ransomware activity).
- **Access & Session Policy:** Real-time Conditional Access App Control proxy (e.g., *allow browser view, block download on unmanaged laptop*).

### Email + Cloud Policy Pipeline

```mermaid
flowchart LR
    E["Inbound Email"] --> P1["Anti-Spam / Spoof\n(SPF/DKIM/DMARC)"]
    P1 --> P2["Anti-Phishing\n(Impersonation + Mailbox Intel)"]
    P2 --> P3["Safe Attachments\n(Dynamic Delivery)"]
    P3 --> P4["Safe Links\n(Time-of-Click Protection)"]
    S["User → SaaS App"] --> CA["Entra Conditional Access"]
    CA -->|"Session Control"| MC["MDCA Reverse Proxy\n(Block Download / Monitor)"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** List **3 common email attack paths** and **3 risky shadow-IT / SaaS behaviors**.

```text
3 Email Attack Paths:
1.
2.
3.

3 Risky Shadow-IT / Cloud App Behaviors:
1.
2.
3.
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 6 Lab — MDO + MDCA Policies & Spoofing Break-It →](./labs/day-06-lab-mdo-mdca-policies.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Safe Links** protects at **time of click** (defeats weaponized-later URLs); **Dynamic Delivery** in Safe Attachments reduces mail delay while sandboxing files.
- **Strict Preset** security policy overrides custom policies for targeted users (e.g., Execs/Finance) — know **policy precedence**!
- **MDCA Session Policy** requires **Entra ID Conditional Access** routing ("Use Conditional Access App Control") to intercept downloads in real time.

### Verified Official Microsoft Learn Links
- [Microsoft Defender for Office 365 Documentation](https://learn.microsoft.com/en-us/defender-office-365/)
- [Microsoft Defender for Cloud Apps Documentation](https://learn.microsoft.com/en-us/defender-cloud-apps/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch01-defender-xdr-setup/day-06-mdo-mdca-policies.md ch01-defender-xdr-setup/labs/day-06-lab-mdo-mdca-policies.md weekly-scores.md
git commit -m "day-06: complete MDO and MDCA policies notes and lab"
git push
```

- [ ] Move to **[Day 7 Capstone →](./day-07-ch01-lab.md)**
