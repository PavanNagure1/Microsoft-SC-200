# Day 16 — Endpoint Investigation & Remediation (Defender for Endpoint)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 15](./day-15-incident-lifecycle.md) · [🧪 Today's Lab](./labs/day-16-lab-endpoint-ir.md) · [Next: Day 17 →](./day-17-email-ir.md) · [📘 Ch 3 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 3 — Incident Response & SOAR Automation |
| **Domain Weight** | Respond to security incidents (35–40%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch03-incident-response-soar/day-16-endpoint-ir.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 16.1 Reading the Device Page & Timeline Like a Forensics Pro
When an endpoint alert fires, open **Assets → Devices → `<DeviceName>`** in `security.microsoft.com`:
- **Overview Tab:** OS build, **Risk level** (`High`/`Medium`/`Low`), **Exposure level**, **Device tags**, **Logged-on users**, onboarding status.
- **Timeline Tab:** Chronological DVR playback of **every process launch, file write, registry change, network socket, logon, and alert** — click **"Go hunt"** on any event to jump straight into Advanced Hunting KQL!
- **Security Recommendations / Software Inventory:** Shows unpatched CVEs or exposed apps explaining *how* the attacker got in!

### 16.2 All 7 Endpoint Response Actions (Know When to Click Each!)
| Action | Exactly What Happens | Keeps Defender Cloud Alive? | Best Use Case | Major Risk / Gotcha |
| --- | --- | :---: | --- | --- |
| **Isolate device — Full** | Cuts **ALL** inbound/outbound network traffic except MDE cloud service! | ✅ Yes | Active ransomware, C2 beacon, confirmed lateral spread | Breaks user productivity & **could crash critical prod servers!** |
| **Isolate device — Selective** | Cuts network traffic **except Outlook, Teams, and Skype for Business** | ✅ Yes | Remote user / VIP still needs IT chat & email during triage | **Unsafe if malware spreads via Teams/Outlook attachments!** |
| **Restrict app execution** | Applies Code Integrity policy allowing **Microsoft-signed executables ONLY** | ✅ Yes | Stopping unsigned droppers / LOLBin payloads without cutting network | May block legitimate third-party line-of-business apps |
| **Run antivirus scan** | Runs remote Quick or Full Microsoft Defender AV scan | ✅ Yes | Post-remediation verification **before releasing isolation!** | Full scan uses CPU/disk briefly |
| **Collect investigation package** | Downloads password-protected `.zip` of forensic artifacts (autoruns, processes, registry, scheduled tasks, browser history, network) | ✅ Yes | **Preserve evidence BEFORE wiping or reimaging!** | Takes a few minutes; doesn't stop an active attacker |
| **Initiate Live Response** | Opens interactive remote CLI shell on the device (audited session!) | ✅ Yes | Deep triage, inspect persistence, pull malware sample, remove rogue task/file | Needs **Advanced feature + RBAC**; avoid disrupting active ops |
| **Stop and Quarantine file** | Terminates running processes + quarantines binary **across the org** (optional indicator block!) | — | Confirmed malicious `.exe`/`.dll` | Requires strong certainty — never quarantine `explorer.exe` or OS files! |

> **Important Note on Releasing Isolation:** You can **Release from isolation** *only after* verifying: (1) malicious process stopped & quarantined, (2) **persistence removed** (scheduled tasks, Run keys, services), (3) **credentials/tokens rotated**, and (4) **Full AV scan returns clean**!

### 16.3 Live Response Essential Command Cheat Sheet
Live Response supports **read-only investigation** and **remediation** commands (requires elevated Live Response permissions; unsigned PowerShell scripts require separate toggle in Advanced Features):

| Command | Category | Purpose |
| --- | :---: | --- |
| `processes` | Inspect | Lists running processes, PIDs, memory, CPU, paths |
| `connections` | Inspect | Displays active TCP/UDP network connections & remote IPs |
| `scheduledtasks` | Inspect | Enumerates scheduled tasks (classic attacker persistence!) |
| `persistence` | Inspect | Lists common autorun/persistence mechanisms (Run keys, services, tasks) |
| `fileinfo <path>` | Inspect | Shows file hashes (`SHA1`/`SHA256`), signer, size, creation time |
| `dir <path>` | Inspect | Lists directory contents |
| `registry` | Inspect | Queries registry keys/values |
| `getfile <path>` | Acquire | Downloads suspicious file securely to SOC browser (max size limit applies) |
| `remediate file <path>` | Remediate | Terminates & quarantines malicious file! |
| `remediate scheduledtask <name>` | Remediate | Deletes malicious scheduled task! |
| `remediate registry <key>` | Remediate | Removes malicious registry persistence! |
| `putfile` / `run` / `library` | Advanced | Upload & run vetted scripts from the **Live Response Library** *(requires **Basic/Advanced** + unsigned script toggle if unsigned!)* |

> **Gotcha:** Live Response sessions **only work while the device is online/powered on** (even if isolated!). It also runs cleanly on **Linux & macOS** with platform-appropriate bash/zsh commands.

### 16.4 Safe Endpoint IR Workflow Diagram

```mermaid
flowchart LR
    A["High-Severity\nPowerShell Alert"] --> B["1. Device Timeline\n(Verify Parent → Child Tree)"]
    B --> C["2. Collect Investigation\nPackage (Preserve Evidence)"]
    C --> D{"Active C2 /\nRansomware?"}
    D -->|"Yes (No Teams Spread)"| E1["3a. Isolate Device\n(Full or Selective)"]
    D -->|"Investigating"| E2["3b. Restrict App Exec\n/ Live Response"]
    E1 --> F["4. Live Response:\nprocesses / connections / scheduledtasks\ngetfile + remediate"]
    E2 --> F
    F --> G["5. Stop & Quarantine File +\nAdd SHA256 / IP Block Indicator"]
    G --> H["6. Clean Full AV Scan\n→ Release Isolation + Reset User Creds"]
```

### 16.5 Common Exam Traps
- **Trap 1:** Picking **Reimage / Wipe immediately** before running **Collect investigation package** — destroys forensic evidence needed for root-cause analysis!
- **Trap 2:** Confusing **Full Isolation** vs **Selective Isolation** (Selective keeps **Outlook, Teams, and Skype for Business** open — never pick Selective if attacker is spreading via Teams/Outlook!).
- **Trap 3:** Picking **`Restrict app execution`** thinking it cuts the attacker's reverse shell over TCP — it only blocks **non-Microsoft-signed executables**; use **Isolate device** to stop network traffic!
- **Trap 4:** Thinking **Live Response** works when a device is **powered off** or **offline** — MDE must reach the device!
- **Trap 5:** Forgetting **`getfile`** vs **`putfile`** (`getfile` *pulls* evidence FROM endpoint; `putfile` *pushes* a script/tool TO endpoint).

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
- **Preserve evidence first** (`Collect investigation package` + Timeline) unless active ransomware demands immediate **Full isolation**.
- **Full vs Selective Isolation:** Selective keeps **Outlook / Teams / Skype for Business** alive.
- **Stop & Quarantine** + **Custom Indicators (hash/IP/URL)** stop org-wide spread.
- Master core **Live Response** commands (`processes`, `connections`, `scheduledtasks`, `persistence`, `getfile`, `remediate`, `library`).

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
