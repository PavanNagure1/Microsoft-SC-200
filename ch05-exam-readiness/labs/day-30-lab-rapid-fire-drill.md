# Day 30 Lab — Rapid-Fire KQL & Scenario Drill (Weakest 20%)

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 30 Notes](../day-30-final-review.md) · [← Day 29 Lab](./day-29-lab-mock-exam-drill.md)

## Objective
Complete this **10-minute rapid-fire final check** from memory. If you nail 8+/10 effortlessly, you are **ready to book Exam SC-200**!

| # | Rapid-Fire Prompt | Your Instant Answer (No Peeking!) |
| :---: | --- | --- |
| 1 | Name the 3 required columns for a **Defender XDR Custom Detection** | |
| 2 | `DeviceProcessEvents` time column vs `SigninLogs` time column | |
| 3 | Password reset alone failed on a stolen session cookie — what 2 extra actions? | |
| 4 | Which **Sentinel tier** cuts cost on verbose allow firewall logs? | |
| 5 | Which **role** lets Sentinel trigger a Logic App Playbook in another RG? | |
| 6 | What happens if a Scheduled rule has `frequency = 1h`, `lookback = 15m`? | |
| 7 | Authorized Red Team triggered a High alert — `TP`, `BP`, or `FP`? | |
| 8 | Which **ASR mode** do you ALWAYS deploy first? | |
| 9 | Which **join kind** returns left rows with NO match on the right? | |
| 10 | Which **isolation mode** keeps Outlook + Teams working? | |

<details>
<summary>✅ Check Final Rapid-Fire Answers</summary>

1. `Timestamp`, `ReportId`, and an entity ID column (`DeviceId`, `AccountObjectId`, `SHA1`/`SHA256`, `NetworkMessageId`, etc.).
2. `Timestamp` (XDR) vs `TimeGenerated` (Sentinel/Azure Monitor).
3. **Revoke sign-in sessions** (and Confirm Compromised) + remove **rogue MFA / OAuth app / inbox rules**.
4. **Basic** or **Auxiliary** log tier.
5. **`Microsoft Sentinel Automation Contributor`**.
6. A **45-minute blind gap** every hour (misses attacks!).
7. **`BP` (Benign Positive)**.
8. **`Audit`** mode (`2`), then inspect `DeviceEvents` before moving to Warn/Block.
9. **`leftanti`**.
10. **Selective Isolation**.

</details>

## Completion Gate
- [ ] Score `___ / 10` (target `>= 8/10`).
- [ ] Final score logged in [weekly-scores.md](../../weekly-scores.md) and pushed to GitHub!
