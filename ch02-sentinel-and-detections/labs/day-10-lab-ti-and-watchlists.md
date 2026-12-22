# Day 10 Lab — Watchlist CSV, TI Indicator Lifecycle & Stale IoC False Positives

> **Lab Navigation:** [🏠 README](../../README.md) · [📘 Day 10 Notes](../day-10-ti-and-watchlists.md) · [← Day 9 Lab](./day-09-lab-connectors-ama.md) · [Next Lab: Day 11 →](./day-11-lab-analytics-rules.md)

## Objective
Validate a **Sentinel Watchlist CSV**, model a **TI indicator lifecycle**, and fix a query suffering from **stale / low-confidence IoC false positives**.

---

## Task 1 — Inspect & Extend the Sample Watchlist CSV

Open [vip-watchlist.csv](../sample-data/vip-watchlist.csv).
1. Which column should you pick as **`SearchKey`** when uploading it to Sentinel? Why?
2. Add **2 more realistic rows** (e.g., an approved Vulnerability Scanner host or a departing employee on notice).
3. Write the KQL snippet that enriches `SigninLogs` with this watchlist (only matching VIPs!):

```kql
let VIPs = _GetWatchlist('VIPUsers') | project UserPrincipalName, RiskTier;
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != 0
| join kind=inner VIPs on $left.UserPrincipalName == $right.UserPrincipalName
| project TimeGenerated, UserPrincipalName, IPAddress, RiskTier, ResultDescription
```

---

## Task 2 — Design a TI Indicator Lifecycle Record

Fill in appropriate values for a newly discovered C2 IP from a TAXII feed:

```yaml
indicator_type: "ipv4-addr"
value: "198.51.100.42"
threat_type: "C2"
confidence_score: 85        # 0-100: when do you alert vs log only?
tlp_level: "TLP:AMBER"     # Traffic Light Protocol
valid_from: "2026-12-22T00:00:00Z"
expiration_date: ""         # Why NEVER set expiry to 2099?
tags: ["ransomware", "taxii-feed"]
```

---

## Task 3 — Intentionally Break It! (Stale IoC Storm)

Look at this **broken** TI matching query:
```kql
ThreatIntelligenceIndicator
| where isnotempty(NetworkIP)
| join kind=inner (
    CommonSecurityLog | where TimeGenerated > ago(1h)
) on $left.NetworkIP == $right.DestinationIP
```

It fires **400 false-positive alerts** overnight matching a legitimate AWS/Azure CDN IP that an attacker rented **9 months ago**.

1. **List the 3 missing filters** on `ThreatIntelligenceIndicator`! *(Hint: `Active`, `ExpirationDateTime`, `ConfidenceScore`, and `summarize arg_max()` for deduplicating updated indicators!)*
2. Rewrite the fixed top block below:

```kql
let FreshTI =
    ThreatIntelligenceIndicator
    // Add your 3 filters + arg_max dedupe here
```

## Self-Check Rubric
- [ ] Selected a unique **`SearchKey`** column in Watchlist CSV.
- [ ] Set a reasonable TI expiration (e.g., 30–90 days for IPs, longer for hashes).
- [ ] Filtered TI on `Active == true`, `ExpirationDateTime > now()`, and minimum `ConfidenceScore`.
