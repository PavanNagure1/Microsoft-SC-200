# Day 20 — Sentinel Automation Rules & Playbooks (Logic Apps & Ticketing)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 19](./day-19-cloud-purview-ir.md) · [🧪 Today's Lab](./labs/day-20-lab-soar-playbooks.md) · [Next: Day 21 →](./day-21-ch03-lab.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-20-soar-playbooks.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 20.1 Automation Rules vs Playbooks (Logic Apps)
Microsoft Sentinel SOAR splits cleanly into **two complementary layers**:

| Feature | **Automation Rules** | **Playbooks (Azure Logic Apps)** |
| --- | --- | --- |
| **Technology** | Built-in Sentinel no-code rules | Full **Azure Logic Apps** workflow engine (Consumption or Standard) |
| **Cost** | **Free** (included in Sentinel) | Pay-per-action / Logic Apps pricing |
| **Speed & Simplicity** | Instant, 30-second setup | More powerful, supports loops, APIs, approvals, conditions |
| **Built-In Actions** | **Change severity**, **Change status/classification**, **Add tags**, **Assign owner**, **Add incident tasks**, **Run Playbook** | Call **400+ connectors**: Teams, Slack, **ServiceNow / Jira**, **VirusTotal / AbuseIPDB**, **Entra ID** (disable user / revoke sessions), **MDE** (isolate), firewalls, email approvals! |
| **Execution Order** | Strict numeric **`Order` (`1`, `2`, `10`, `20`…)** — lowest number runs **first**! | Triggered by an **Automation Rule** OR **manually** from an incident/alert |
| **Triggers Supported** | *When incident is created*, *When incident is updated*, *When alert is created* | **`Microsoft Sentinel incident`** OR **`Microsoft Sentinel alert`** (**MUST match caller!**) |

> **Golden Rule:** Never build a Logic App just to tag an incident, assign Tier 2, or auto-close a benign test alert — use a **free Automation Rule**! Use a **Playbook** only when you need **external APIs, enrichment, ticketing, approvals, or cross-product remediation**!

### 20.2 The 3 Most Tested Sentinel Playbook Failure Modes (Memorize!)
1. **Missing Trigger Permission (RBAC #1):**
   - For an Automation Rule to invoke a Logic App Playbook, Sentinel's managed service identity (**`Azure Security Insights`**) MUST hold the **`Microsoft Sentinel Automation Contributor`** role on the **Resource Group** containing the Logic App! *(Configured via **Automation Rule → Manage playbook permissions**!)*
2. **Missing Analyst Manual-Run Permission (RBAC #2):**
   - For a SOC Analyst (`Sentinel Responder`) to click **Actions → Run playbook** manually on an incident, the analyst needs **`Microsoft Sentinel Playbook Operator`** on the Playbook's Resource Group!
3. **Trigger Mismatch (`Incident` vs `Alert`):**
   - An **`Incident-created` / `Incident-updated`** Automation Rule can **ONLY** attach a Logic App whose first step is the **`Microsoft Sentinel incident`** trigger!
   - An **`Alert-created`** Automation Rule can **ONLY** attach a Logic App using the **`Microsoft Sentinel alert`** trigger!
   - *(If your new Playbook is mysteriously missing from the dropdown — check the trigger first!)*

### 20.3 Playbook Authentication Best Practice (Never Hardcode Secrets!)
- **Preferred:** **System-assigned or User-assigned Managed Identity** (passwordless authentication to Microsoft Sentinel, Graph API, Entra ID, Azure Key Vault, MDE!).
- **For Third-Party APIs (VirusTotal, ServiceNow, Slack):** Store API keys inside **Azure Key Vault** and retrieve them via the Logic App's Managed Identity (secure inputs/outputs ON so keys never leak in Logic App run history!).
- **Also:** Enable **Incident-level Least Privilege** — don't give every playbook Global Admin!

### 20.4 Real-World Automation Rule Ordering Example
Suppose you have 3 Automation Rules:
- **Order `1` — `Auto-Close-RedTeam`:** If title/tag contains `[TEST-REDTEAM]` → Set Status = `Closed (Benign Positive)` *(Stops further noise if conditions check status != Closed!)*
- **Order `10` — `Enrich-and-Page-High`:** If Severity = `High` AND Status != `Closed` → Assign `Tier-2-OnCall` + **Run Playbook `PB-Enrich-Teams-SNOW`**
- **Order `20` — `Add-Identity-Tasks`:** If Tactic = `CredentialAccess` AND Status != `Closed` → **Add incident tasks**: *1. Revoke sessions*, *2. Audit MFA methods*, *3. Inspect OAuth grants*.

> **Watch the Order Bug:** If `Auto-Close-RedTeam` were accidentally given Order **`50`**, **`Enrich-and-Page-High` (Order `10`) would run FIRST** and wake up the on-call engineer on Teams + cut a ServiceNow P1 ticket for a fake red-team drill!

### 20.5 SOAR Orchestration Flow Diagram

```mermaid
flowchart LR
    I["Incident Created\n(High Severity)"] --> AR1["Automation Rule #1 (Order 1)\nSkip/Close Known Red Team (BP)"]
    AR1 --> AR2["Automation Rule #2 (Order 10)\nAssign Tier 2 + Run Playbook"]
    AR2 -->|"Requires Sentinel\nAutomation Contributor!"| LA["Azure Logic App Playbook\n(Trigger: Sentinel Incident!)"]
    LA --> VT["Enrich IP/Hash via\nVirusTotal (Key Vault Secret)"]
    LA --> TM["Post Adaptive Card to\nTeams / Slack"]
    LA --> SN["Open ServiceNow / Jira\nTicket"]
    LA --> CM["Write Ticket ID + Verdict\nBack as Sentinel Comment"]
```

### 20.6 Common Exam Traps
- **Trap 1:** Building a **Logic App** for something an **Automation Rule** does natively (assign owner, add tag, change severity, add task, close incident)!
- **Trap 2:** Granting `Sentinel Contributor` when the error says the Automation Rule can't run the Playbook → need **`Microsoft Sentinel Automation Contributor`** on the Playbook's **Resource Group**!
- **Trap 3:** Putting **`Alert` trigger** inside a Playbook meant to run on **`Incident created`** Automation Rules!
- **Trap 4:** Putting suppression/auto-close rules at a **higher Order number** than notification/ticketing rules!
- **Trap 5:** Hardcoding API keys or passwords inside Logic App HTTP actions instead of using **Managed Identity + Azure Key Vault**!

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
- **Automation Rules** = free, fast, ordered (`1, 2, 10…`) built-in actions; **Logic App Playbooks** = external APIs, enrichment, ticketing, multi-step containment.
- **`Microsoft Sentinel Automation Contributor`** = lets Sentinel *trigger* Playbooks automatically; **`Playbook Operator`** = lets analysts *manually run* them.
- **Trigger match mandatory:** `Incident` trigger for Incident rules; `Alert` trigger for Alert rules.
- Always authenticate playbooks via **Managed Identity** + **Key Vault**.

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
