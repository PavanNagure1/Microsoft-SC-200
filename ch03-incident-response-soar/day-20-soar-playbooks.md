# Day 20 — Sentinel Automation Rules & Playbooks (Logic Apps & Ticketing)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 19](./day-19-cloud-purview-ir.md) · [🧪 Today's Lab](./labs/day-20-lab-soar-playbooks.md) · [Next: Day 21 →](./day-21-ch03-lab.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-20-soar-playbooks.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

**SOAR** in Microsoft Sentinel uses **two layers** working together:
1. **Automation Rules (Fast, Built-In, No Code):**
   - Run in strict numeric **Order** (1, 2, 3…).
   - Simple actions: **Change severity**, **Change status/classification**, **Add tags**, **Assign owner**, **Add task**, OR **Run Playbook**!
   - Triggers: *When incident is created*, *When incident is updated*, *When alert is created*.
2. **Playbooks (Azure Logic Apps — Rich Orchestration):**
   - Call external APIs: **Slack / Teams** notifications, **ServiceNow / Jira** tickets, **VirusTotal / AbuseIPDB** enrichment, **Entra ID** disable user / revoke sessions, **MDE** isolate device.
   - **Authentication Best Practice:** Use **Managed Identity** (or Key Vault) — NOT hardcoded secrets!
   - **Crucial Permission:** Grant **`Microsoft Sentinel Automation Contributor`** to Sentinel's service principal (`Azure Security Insights`) on the **resource group** containing the Logic App, otherwise the Automation Rule **cannot trigger** the Playbook!

```mermaid
flowchart LR
    I["Incident Created\n(High Severity)"] --> AR1["Automation Rule #1\n(Order 10: Tag + Assign Tier 2)"]
    AR1 --> AR2["Automation Rule #2\n(Order 20: Run Playbook)"]
    AR2 --> LA["Azure Logic App Playbook"]
    LA --> VT["Enrich IP/Hash\n(VirusTotal / TI)"]
    LA --> TM["Post Card to Teams / Slack\n+ Create ServiceNow Ticket"]
    LA --> CM["Comment Back on Sentinel Incident"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch an automated workflow that **enriches an IP**, posts to **Teams/Slack**, opens a **ServiceNow ticket**, and **auto-closes** known benign test alerts.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 20 Lab — Automation Rule + Logic App & Broken RBAC →](./labs/day-20-lab-soar-playbooks.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Simple triage changes** (assign owner, add tag, change severity, close FP) → use **Automation Rule** (free, instant, no Logic App needed!).
- **External integrations / multi-step orchestration** (Teams, ServiceNow, VT, block IP) → **Automation Rule → Logic App Playbook**!
- **Trigger mismatch trap:** An **Alert-triggered** Logic App cannot be attached to an **Incident-created** Automation Rule (and vice versa)!
- **RBAC trap:** Sentinel needs **`Microsoft Sentinel Automation Contributor`** on the Playbook's Resource Group!

### Verified Official Microsoft Learn Links
- [Microsoft Sentinel Documentation](https://learn.microsoft.com/en-us/azure/sentinel/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch03-incident-response-soar/day-20-soar-playbooks.md ch03-incident-response-soar/labs/day-20-lab-soar-playbooks.md weekly-scores.md
git commit -m "day-20: complete Sentinel Automation Rules and Playbooks lab"
git push
```

- [ ] Move to **[Day 21 Capstone →](./day-21-ch03-lab.md)**
