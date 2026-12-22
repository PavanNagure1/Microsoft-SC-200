# Daily Learning Workflow (5-Step Chain)

[← Back to README](./README.md) · [Weekly Scores →](./weekly-scores.md)

Every single day (Days 1–30) uses the same tight feedback loop so knowledge actually sticks and turns into hands-on muscle memory.

## The 5-Step Daily Loop

| Step | Who Leads | What Happens | Where It Lives |
| :---: | --- | --- | --- |
| **1** | AI / Notes | Short theory + real SOC example + ASCII/Mermaid diagram | `day-XX-*.md` → Step 1 |
| **2** | **You** | Your rough sketch, prediction, or plain-English idea *before* peeking | `day-XX-*.md` → Step 2 |
| **3** | **You** | Hands-on lab / KQL / policy config + **intentionally break something** | `labs/day-XX-lab-*.md` |
| **4** | Together | Review your outputs, fix errors, understand *why* it broke | `day-XX-*.md` → Step 4 |
| **5** | Together | Finalize clean notes + verified Microsoft Learn links + Git commit/push | `day-XX-*.md` → Step 5 + GitHub |

## Chat Prompts to Run the Chain

- **Start:** `Start Day 1`
- **Submit Step 2:** Paste your sketch/answer for Step 2
- **Submit Step 3:** Paste your lab output, KQL query, config, or break-it findings
- **Advance:** `Day 1 complete, give me Day 2` (repeat through Day 30)
- **Chapter End (Days 7, 14, 21, 28):** Finish `99-chapter-summary.md`, take the 10-question quiz, log score in `weekly-scores.md`, then commit & push!

## Git Commit Convention

Use clean, searchable daily commits:

```powershell
# Daily study commit
git add .
git commit -m "day-01: complete SOC ecosystem notes and lab"
git push

# End-of-chapter commit
git add .
git commit -m "ch01: complete chapter 1 summary and week 1 quiz score"
git push
```

## Security Hygiene Before Every Push

- Never commit real tenant IDs, client secrets, API keys, passwords, or real user/company telemetry exports.
- Scrub emails, IPs, hostnames, and subscription IDs from screenshots or pasted outputs.
- Double-check `git status` and `git diff --staged` before pushing if your repo is **Public**.
