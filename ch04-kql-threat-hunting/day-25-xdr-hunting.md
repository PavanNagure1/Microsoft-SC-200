# Day 25 — Threat Hunting in Defender XDR (Advanced Hunting, TI & Hunting Graphs)

> **Chain Navigation:** [🏠 README](../README.md) · [← Day 24](./day-24-sc200-schemas.md) · [🧪 Today's Lab](./labs/day-25-lab-xdr-hunting.md) · [Next: Day 26 →](./day-26-sentinel-hunting.md) · [📘 Ch 4 Summary](./99-chapter-summary.md)

| Metadata | Details |
| --- | --- |
| **Chapter** | Ch 4 — KQL & Proactive Threat Hunting |
| **Domain Weight** | Perform threat hunting (20–25%) |
| **Status** | `[ ] Not Started` · `[ ] In Progress` · `[ ] Completed` |
| **Target File** | `ch04-kql-threat-hunting/day-25-xdr-hunting.md` |

---

## Step 1 — Detailed Theory, Architecture & Real SOC Example

### 25.1 What Makes Defender XDR Advanced Hunting Special
**Advanced Hunting** (`security.microsoft.com` → **Hunting → Advanced hunting**) gives you a unified, blazing-fast KQL workbench over **30 days of raw cross-workload telemetry** (`Device*`, `Email*`, `Identity*`, `CloudAppEvents`, `AlertInfo`, `AlertEvidence`).

- **Built-in Schema Browser & Query Samples:** Explore tables, column descriptions, and Microsoft's community queries directly inside the left pane.
- **Query Modes:** Run ad-hoc **Hunts**, save **Shared Queries** for your SOC team, **Save to Custom Detection**, **Export CSV**, or click **Take actions** directly on returned devices, files, emails, or users!
- **Built-in Limits to Know:**
  - **Retention:** **30 days** default raw telemetry! *(Anything older requires **Microsoft Sentinel** or Event Hub/Storage export!)*
  - **CPU/Row Caps:** Queries timeout after ~10 minutes and display up to **10,000 rows** in the portal preview (aggregate with `summarize` or tighten time windows!).
  - **Schema Difference:** Uses **`Timestamp`** (never `TimeGenerated`!).

### 25.2 The "Blast Radius" Pivoting Methodology
Great threat hunters never stop at the **first alert or laptop**! Given **any single seed artifact** (account, device, IP, hash, or email sender), pivot **outward** across every table to find *every* affected entity:

| Starting Seed | Pivot Query / Table | Discovers |
| --- | --- | --- |
| **Compromised User (`alice@`)** | `DeviceLogonEvents`, `EmailEvents`, `CloudAppEvents`, `IdentityLogonEvents` | Every laptop she touched, emails forwarded, SaaS files downloaded, AD logons |
| **Compromised Device (`DeviceId`)** | `DeviceProcessEvents`, `DeviceFileEvents`, `DeviceRegistryEvents`, `DeviceNetworkEvents` | Malware dropped, persistence added, C2 IPs/ports, other logged-on users |
| **Malicious File Hash (`SHA256`)** | `DeviceFileEvents`, `DeviceProcessEvents`, `EmailAttachmentInfo` | **Every other host or inbox** carrying the exact same malware binary! |
| **C2 IP / Domain (`RemoteIP` / `RemoteUrl`)** | `DeviceNetworkEvents`, `EmailUrlInfo`, `UrlClickEvents` | Other infected endpoints beaconing to the same attacker server |
| **Phishing Sender / Domain** | `EmailEvents` → `UrlClickEvents` | Every recipient + exactly **who clicked**! |

> **Why Short Time-Window Correlation Matters:** Joining `DeviceProcessEvents` and `DeviceNetworkEvents` on `DeviceId` *alone* matches a Word macro from Monday with a browser connection on Friday! Always add a tight temporal join filter like:
> `| where NetTime between (ProcTime .. (ProcTime + 5m))`

### 25.3 Hunting Graphs, Defender TI & Query Actions
- **Attack Story / Hunting Graphs (Graph-based Investigation):** Visually connects entities (`User → Device → Process → File → IP → Email`) so you spot lateral hops and shared infrastructure instantly!
- **Microsoft Defender Threat Intelligence (MDTI) Integration:** Enrich discovered IPs, domains, hashes, and CVEs with **reputation scores, actor profiles, passive DNS, WHOIS, and SSL certs** right inside the Defender portal!
- **Go Hunt:** From almost any alert, Device Timeline event, or Email entity page, click **`Go hunt`** — Defender auto-writes the KQL query pre-filled with that entity's IDs!
- **Take Actions Right From Results:** Select rows containing `DeviceId`, `SHA256`, `NetworkMessageId`, or `AccountObjectId` → click **Take actions** to isolate, quarantine, soft-delete, or force password reset directly without leaving Advanced Hunting!

### 25.4 Blast Radius Pivot Diagram

```mermaid
flowchart TD
    U["Seed: Compromised User\nalice@contoso.example"] --> D["DeviceLogonEvents\n(WKSTN-14, SRV-FILE02)"]
    U --> E["EmailEvents\n(12 external forwards)"]
    U --> C["CloudAppEvents\n(Bulk SharePoint download)"]
    D --> P["DeviceProcessEvents\n(winword → powershell → svc.exe)"]
    P -->|"Time Window: +5m!"| N["DeviceNetworkEvents\n(C2 IP: 203.0.113.77)"]
    N --> O["Pivot BACK on RemoteIP:\nFind 3 OTHER infected hosts!"]
```

### 25.5 Common Exam Traps
- **Trap 1:** Querying `where Timestamp > ago(60d)` inside Defender XDR Advanced Hunting expecting hits from **45 days ago** → **30-day default retention!** Use **Sentinel** for > 30 days!
- **Trap 2:** Joining two `Device*` tables on `DeviceId` **without a correlation time window** (`between (t .. t+5m)`) — explodes row count with unrelated events!
- **Trap 3:** Pivoting only on `DeviceName` instead of **`DeviceId`** (hostnames can be renamed or reused; `DeviceId` is globally unique!).
- **Trap 4:** Forgetting that **Advanced Hunting uses `Timestamp`**, not `TimeGenerated`!

---

## Step 2 — Your Turn First (Before Peeking at the Lab)

> **Prompt:** Sketch how **one compromised user account** maps outward to a **"blast radius" graph** across Email, Devices, Network, and Cloud Apps.

```text
Your rough sketch:


```

---

## Step 3 — Hands-On Lab & Break-It Challenge

Open the dedicated lab sheet: **[🧪 Day 25 Lab — Multi-Table XDR Blast-Radius Hunt →](./labs/day-25-lab-xdr-hunting.md)**

---

## Step 4 — Check & Fix Together

| Question / Gap Found | What Was Wrong / Missing | Correct SC-200 Concept |
| --- | --- | --- |
| | | |

---

## Step 5 — Final Notes, Official Links & Git Commit

### Key Exam Takeaways
- **30-day default retention** in Defender XDR Advanced Hunting (export/connect to Sentinel for longer!).
- Pivot on **unique immutable IDs** (`DeviceId`, `SHA256`, `NetworkMessageId`, `AccountObjectId`) with **tight time windows**.
- Use **`Go hunt`**, **MDTI context**, and **`Take actions`** directly from query results; promote proven hunts to **Custom Detections**!

### Verified Official Microsoft Learn Links
- [Microsoft Defender XDR Documentation](https://learn.microsoft.com/en-us/defender-xdr/)
- [Study guide for Exam SC-200](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-200)

### Commit & Advance
```powershell
git add ch04-kql-threat-hunting/day-25-xdr-hunting.md ch04-kql-threat-hunting/labs/day-25-lab-xdr-hunting.md weekly-scores.md
git commit -m "day-25: complete Defender XDR Advanced Hunting and blast radius lab"
git push
```

- [ ] Move to **[Day 26 Notes →](./day-26-sentinel-hunting.md)**
