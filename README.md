# MySQL Database Extortion: DFIR Case Study

A controlled lab database was wiped and held for ransom. This repository documents the
investigation: what the logs prove, what they only suggest, and what they cannot answer.

**Author:** Anurag Paudel  
**Environment:** Controlled Windows 11 Azure VM running MySQL, synthetic data only  
**Tools:** KQL · Microsoft Defender for Endpoint · Azure Traffic Analytics · MySQL audit logs

**[Read the final incident report (PDF)](Analysis%20of%20Breach-%20The%20Final%20Report-%20Anurag%20Paudel.pdf)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/summary-tiles-dark.svg">
  <img alt="Incident at a glance: 3 databases destroyed; 30 tables dropped in 80 seconds; 9 external IPs logged in as MySQL root out of 12 sources that tried; 25,606 inbound network flows recorded 10 to 13 August 2026." src="assets/summary-tiles-light.svg" width="100%">
</picture>

## Contents

- [Project overview](#project-overview)
- [Incident timeline](#incident-timeline)
- [What the evidence shows](#what-the-evidence-shows)
- [Evidence boundary](#evidence-boundary)
- [Host comparison: before and after](#host-comparison-before-and-after)
- [Incident response lifecycle](#incident-response-lifecycle)
- [Skills demonstrated](#skills-demonstrated)
- [Repository contents](#repository-contents)

## Project overview

I deployed a Windows virtual machine running MySQL, intentionally reduced selected security
controls within the lab, and seeded the database with synthetic data. I then monitored the
environment for 48 hours and investigated the resulting telemetry after compromise
indicators appeared.

The investigation confirmed destructive database activity and ransom-note content. The note
claimed that database data had been copied and demanded Bitcoin. **Completed data
exfiltration is not asserted, because the available telemetry does not prove it.** That
distinction is intentional and follows evidence-based incident-reporting practice.

```mermaid
flowchart LR
    A[MySQL authentication<br/>and query logs] --> E[Confirmed<br/>Destructive SQL and ransom note<br/>across three databases]
    B[Defender for Endpoint<br/>logon telemetry] --> F[Lead<br/>External administrator<br/>network and RDP logons]
    C[Azure network<br/>flow logs] --> G[Context<br/>Continuous internet probing<br/>of the exposed VM]
    D[MDE live-response packages<br/>before and after] --> H[Negative finding<br/>No persistence or<br/>malicious binary identified]
```

## Incident timeline

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/incident-timeline-dark.svg">
  <img alt="Incident timeline for 10 August 2026: a denied Telnet probe at 2:54 PM, external administrator logons at 4:19 PM and 7:54 PM, a successful external MySQL root login at 8:17 PM, ransom-note tables and table drops from 8:18 PM, all three databases dropped at 9:26 PM, and the ransom note replaced on 12 August at 12:02 AM." src="assets/incident-timeline-light.svg" width="100%">
</picture>

From the first ransom-note table to the last table drop, the first wave took **80 seconds**
and removed **30 tables** across `alp_corp_dc`, `sakila` and `world`. The databases
themselves were dropped about an hour later, and root's write privileges were revoked.

The administrator logons at 4:19 PM and 7:54 PM are recorded as separate host-access leads.
No evidence links them to the MySQL activity, so the report does not merge them into one
attack chain.

## What the evidence shows

### Who reached the database

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mysql-logins-by-source-dark.svg">
  <img alt="Bar chart of MySQL logins by external source. 64.89.163.167: 36 succeeded, 2 failed. 77.90.185.30: 4 succeeded, 18 failed. 64.89.163.93: 8 succeeded, 2 failed. 213.209.159.115: 1 succeeded, 6 failed. 64.89.163.176: 4 succeeded, 2 failed. 64.89.163.169: 3 succeeded, 2 failed. 77.90.185.21: 1 succeeded, 3 failed. Five other sources: 2 succeeded, 4 failed." src="assets/mysql-logins-by-source-light.svg" width="100%">
</picture>

Twelve external sources attempted MySQL authentication and **nine of them logged in as
root**. Remote root access was one of the controls deliberately weakened for the lab.

`77.90.185.30` is the strongest temporal lead: failed `root`, `admin` and `sa` attempts,
then a successful root login over TLS at 8:17 PM, one minute before the destructive queries
began. The query log does not record which connection ran each statement, so the report
treats this as a lead and not as attribution.

<details>
<summary>Data table</summary>

| Source | Succeeded | Failed |
| --- | ---: | ---: |
| 64.89.163.167 | 36 | 2 |
| 77.90.185.30 | 4 | 18 |
| 64.89.163.93 | 8 | 2 |
| 213.209.159.115 | 1 | 6 |
| 64.89.163.176 | 4 | 2 |
| 64.89.163.169 | 3 | 2 |
| 77.90.185.21 | 1 | 3 |
| 5 other sources | 2 | 4 |

98 external authentication records. A further 12 local or unattributed records are excluded.

</details>

### What the internet was knocking on

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/most-targeted-ports-dark.svg">
  <img alt="Bar chart of the ten most targeted destination ports: Telnet 23 with 646 flow records, RDP 3389 with 479, SSH 22 with 251, port 8080 with 148, HTTPS 443 with 148, HTTP 80 with 144, MySQL 3306 with 96, SIP 5060 with 95, ADB 5555 with 65, and port 8081 with 64." src="assets/most-targeted-ports-light.svg" width="100%">
</picture>

Telnet, RDP and SSH lead, and MySQL's port 3306 is in the top ten. These ten ports account
for only 8% of inbound flow records. The rest is spread across more than 11,000 other
ports, which is the signature of broad, automated internet scanning and not of one
targeted attacker.

<details>
<summary>Data table</summary>

| Port | Service | Inbound flow records |
| ---: | --- | ---: |
| 23 | Telnet | 646 |
| 3389 | RDP | 479 |
| 22 | SSH | 251 |
| 8080 | HTTP alternate | 148 |
| 443 | HTTPS | 148 |
| 80 | HTTP | 144 |
| 3306 | MySQL | 96 |
| 5060 | SIP | 95 |
| 5555 | ADB | 65 |
| 8081 | HTTP alternate | 64 |

</details>

### How constant the pressure was

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/inbound-flows-per-hour-dark.svg">
  <img alt="Column chart of inbound network flow records per hour from 10 to 13 August 2026. Active hours hold roughly 800 to 1,000 records each, with a peak of 1,501. A marker shows the destructive queries beginning at 8:18 PM on 10 August, during an otherwise ordinary hour." src="assets/inbound-flows-per-hour-light.svg" width="100%">
</picture>

In the hours with flow records, the VM received roughly 800 to 1,000 inbound flow records
per hour, peaking at 1,501. The destructive queries began during an hour that looks like
every other hour. Network volume alone would not have flagged this incident. The evidence
is in the database audit log.

Hours without a bar have no flow records in the export. The cause is not determined from
the available data.

## Evidence boundary

| Boundary | Conclusion |
| --- | --- |
| **Confirmed** | Destructive SQL statements against `alp_corp_dc`, `sakila` and `world`. Ransom-note content inserted into `RECOVER_YOUR_DATA` tables, including a Bitcoin demand, contact email, URL and DATAID. |
| **Leads** | Remote MySQL root authentication from external sources. Administrator network and RDP logons from external IPs. |
| **Not determined** | Initial access path, executing host process, persistence mechanism, completed exfiltration, attacker identity. |
| **Key negative finding** | The confirmed ransom-note indicators and relevant source IPs do not appear in the readable MDE package artifacts, so the database and host evidence sets cannot be causally linked from this dataset. |

## Host comparison: before and after

Two MDE live-response packages were compared: a baseline captured before the destructive
queries and a second captured after the confirmed database impact.

| Artifact | Baseline | After | Assessment |
| --- | --- | --- | --- |
| Running processes | 186 | 120 | Expected after a reboot. No persistence finding. |
| Services | 272 rows | 248 rows | State changes in Windows components only. No new named service or driver. |
| Scheduled tasks | - | 3 OneDrive and 3 SoftLanding tasks added | Benign Windows and OneDrive activity. |
| Prefetch files | - | 74 added | Windows, Defender, Edge, OneDrive and collection utilities. No unknown executable. |
| Listening ports | MySQL 3306/33060, RDP 3389 | Unchanged | Exposure risk, not proof of compromise. |
| App Control user mode | Audit | **Off** | Suspicious. Maps to ATT&CK T1562.001. Actor and cause not determined. |

Verdict: inconclusive at medium confidence. The later package shows no newly identified
non-Microsoft binary, account, named service or executable persistence.

## Incident response lifecycle

| Phase | Work completed |
| --- | --- |
| Preparation | Built a controlled VM and MySQL environment; seeded synthetic data and prepared telemetry collection. |
| Detection and analysis | Reviewed MySQL authentication/query logs, MDE telemetry, Windows logons, and network analytics. |
| Containment | Isolated the affected VM to stop further access while preserving available evidence. |
| Eradication | Rotated credentials and hardened the VM and database access posture. |
| Recovery | Restored a verified backup and validated the recovered environment. |
| Lessons learned | Documented exposure, logging, credential, backup, and monitoring improvements. |

## Skills demonstrated

- DFIR incident lifecycle management
- MySQL audit-log analysis and destructive-query investigation
- Microsoft Defender for Endpoint live-response package comparison
- KQL threat hunting and timeline reconstruction
- IOC extraction, validation, and negative-correlation analysis
- Evidence handling, confidence assessment, and professional incident reporting
- VM isolation, credential rotation, system hardening, backup restoration, and validation

## Reporting discipline

The final report separates confirmed facts from suspicious leads and evidence gaps. It does
not attribute the compromise to a specific actor, claim completed exfiltration, or assert a
host-level persistence mechanism where the supplied artifacts do not support those
conclusions.

## Repository contents

- `Analysis of Breach- The Final Report- Anurag Paudel.pdf` - final portfolio report
- `README.md` - project overview and findings
- `assets/` - charts in this README, generated from aggregate counts of the evidence exports
- `.gitignore` - prevents raw logs, MDE packages, screenshots, and working artifacts from being published

## Evidence handling

Raw investigation packages, telemetry exports, screenshots, and earlier report drafts remain
local and are intentionally excluded from this repository. The charts above contain
aggregate counts only. The environment used synthetic data and was intended only for
controlled learning and portfolio demonstration.
