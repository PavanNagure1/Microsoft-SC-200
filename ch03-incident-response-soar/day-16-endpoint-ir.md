# Day 16 — Endpoint Investigation & Remediation (Defender for Endpoint)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 15](./day-15-incident-lifecycle.md) · [🧪 Today's Lab](./labs/day-16-lab-endpoint-ir.md) · [Next: Day 17 →](./day-17-email-ir.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-16-endpoint-ir.md` |

---

## Step 1 — Short Theory + Real Example + Diagram

When a laptop triggers a severe endpoint alert, **Defender for Endpoint (MDE)** gives you **graduated response actions** on the Device Page — pick the *right* action so you stop the attacker **without destroying evidence or crashing critical operations**!

### Core Endpoint Response Actions
| Action | What It Does | Keeps Defender Connection Alive? | Best For |
| --- | --- | :---: | --- |
| **Isolate device (Full)** | Disconnects machine from entire network (except Defender cloud!) | ✅ Yes | Active ransomware / C2 beacon |
| **Isolate device (Selective)** | Keeps **Outlook, Teams, and Skype for Business** working while blocking everything else | ✅ Yes | VIP / remote user still needs comms |
| **Restrict app execution** | Only allows **Microsoft-signed** executables to run | ✅ Yes | Suspicious LOLBins/unsigned binaries |
| **Run antivirus scan** | Quick or Full Defender AV scan | ✅ Yes | Post-cleanup verification |
| **Collect investigation package** | Zips forensic logs (processes, registry, tasks, network) for offline review | ✅ Yes | Preserving evidence **before** wipe |
| **Initiate Live Response** | Interactive remote shell (`processes`, `fileinfo`, `getfile`, `remediate`, `run`) | ✅ Yes | Deep hands-on triage & file pull |
| **Stop and Quarantine file** | Kills running process & quarantines binary across org | — | Confirmed malware binary |

```mermaid
flowchart LR
    A["Suspicious PowerShell\nAlert on Laptop"] --> B["1. Device Timeline\n(Process Tree & Parent)"]
    B --> C["2. Collect Investigation\nPackage (Preserve Evidence)"]
    C --> D{"Active C2 /\nRansomware?"}
    D -->|"Yes"| E["3. Isolate Device\n(Full vs Selective)"]
    D -->|"Checking"| F["3. Live Response\n(Inspect files/tasks)"]
    E --> F
    F --> G["4. Stop & Quarantine File\n+ Block Hash Indicator"]
    G --> H["5. Release Isolation\nAfter Clean AV Scan"]
```

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** List your **first 5 steps** (in exact order!) after receiving a **High-severity suspicious encoded PowerShell alert** on a Finance laptop.

```text
1.
2.
3.
4.
5.
```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 16 Lab — Live Response, Device Timeline & Isolation Trade-Off →](./labs/day-16-lab-endpoint-ir.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **Never immediately reboot/reimage before collecting evidence** (`Collect investigation package` + Device Timeline) unless active ransomware demands instant full isolation first!
- **Full vs Selective Isolation:** Selective keeps **Outlook / Teams / Skype for Business** open; Full cuts **all** non-Defender traffic.
- Remember **Live Response** commands (`processes`, `connections`, `scheduledtasks`, `persistence`, `getfile`, `remediate`, `library`) and the **10-minute/session + RBAC** requirements.

### Verified Official Microsoft Learn Links
- [Microsoft Defender for Endpoint Documentation](https://learn.microsoft.com/en-us/defender-endpoint/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch03-incident-response-soar/day-16-endpoint-ir.md ch03-incident-response-soar/labs/day-16-lab-endpoint-ir.md weekly-scores.md
git commit -m "day-16: complete endpoint IR and Live Response lab"
git push
```

- [ ] Move to **[Day 17 Notes →](./day-17-email-ir.md)**
