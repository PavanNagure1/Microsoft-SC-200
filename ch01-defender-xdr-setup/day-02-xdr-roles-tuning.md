# Day 2 — Defender XDR Roles, Notifications & Alert Tuning/Suppression

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 1](./day-01-soc-ecosystem.md) · [🧪 Today's Lab](./labs/day-02-lab-xdr-roles-tuning.md) · [Next: Day 3 →](./day-03-mde-onboarding.md) · [📘 Ch 1 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 1 — Foundations & Microsoft Defender XDR Setup |
| **Domain Weight** | Manage a security operations environment (40–45%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch01-defender-xdr-setup/day-02-xdr-roles-tuning.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

Poorly tuned Defender XDR creates **alert fatigue** and **over-privileged analysts**:
- **Unified RBAC (Role-Based Access Control):** Follow **least privilege**. Split *Security Reader* (view only), *Tier 1 Analyst* (triage, classify, comment), *Tier 2 / IR Lead* (isolate devices, Live Response, manage alerts), and *Security Administrator* (global tenant policies, connectors, suppressions). Scope permissions to **device groups** or **data sources** where needed.
- **Email Notifications:** Configure rules for **new alerts/incidents** filtered by **severity** (High/Medium/Low/Informational), **device group**, and **workload**. Don't email everyone for Low/Informational alerts!
- **Alert Tuning (Suppression Rules):** Automatically hide or resolve *known-good, recurring false positives* (e.g., an internal vulnerability scanner IP or approved admin script) using exact conditions (file SHA-1/SHA-256, command line, device group, folder path).

### Real SOC Example
A legitimate IT deployment tool (`ccmexec.exe` running a signed PowerShell inventory script on `Servers-Prod`) triggers 300 Medium alerts per week. Analysts start ignoring all Medium alerts — missing a real attacker hiding in the same queue. **Fix:** Create a narrowly scoped **alert suppression rule** matching exact **file hash + parent process + device group + command line**, NOT just suppressing the alert title globally!

### Access & Tuning Flow

```mermaid
flowchart TD
    A["Incoming Alert"] --> B{"Matches narrow\nAlert Tuning Rule?"}
    B -->|"Yes (known-good exact match)"| C["Suppress / Auto-Resolve\n(Audit periodically!)"]
    B -->|"No"| D["Unified Incident Queue"]
    D --> E{"Severity & Device Group"}
    E -->|"High / Critical"| F["Immediate Email / Teams +\nTier 2 / On-Call"]
    E -->|"Medium"| G["Queue Triage +\nTier 1 Analyst"]
    E -->|"Low / Informational"| H["Dashboard Only\n(No email page!)"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch **who gets notified** for **High vs Low** alerts in a 24×7 SOC, and explain **two reasons** alert fatigue leads to a missed breach.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 2 Lab — RBAC Matrix & Over-Suppression Risk →](./labs/day-02-lab-xdr-roles-tuning.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Unified RBAC in Defender XDR** centralizes permissions across MDE, MDO, MDI, and MDCA — prefer least-privilege scoped roles over Global Admin / Security Admin.
- Always **scope suppression rules narrowly** (hash, path, signer, specific device group) and choose **Hide alert** vs **Resolve alert** carefully based on audit needs.
- Review suppression rules regularly; attackers love abusing broad exclusions or approved admin tools (LOLBins).

### Verified Official Microsoft Learn Links
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Microsoft Defender for Endpoint Documentation](https://learn.microsoft.com/en-us/defender-endpoint/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch01-defender-xdr-setup/day-02-xdr-roles-tuning.md ch01-defender-xdr-setup/labs/day-02-lab-xdr-roles-tuning.md weekly-scores.md
git commit -m "day-02: complete Defender XDR RBAC, notifications, and alert tuning lab"
git push
```

- [ ] Move to **[Day 3 Notes →](./day-03-mde-onboarding.md)**
