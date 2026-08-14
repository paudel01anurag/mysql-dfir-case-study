# MySQL Database Extortion DFIR Case Study

**Author:** Anurag Paudel  
**Environment:** Controlled Windows VM and MySQL lab  
**Focus:** Detection, investigation, containment, recovery, and lessons learned

[Read the final incident report (PDF)](Analysis%20of%20Breach-%20The%20Final%20Report-%20Anurag%20Paudel.pdf) | [Download the editable DOCX](The%20Final%20Report-%20Anurag%20Paudel.docx)

## Project Overview

This project documents a controlled digital forensics and incident response lab. I deployed a Windows virtual machine running MySQL, intentionally reduced selected security controls within the lab, and seeded the database with synthetic data. I then monitored the environment for 48 hours and investigated the resulting telemetry after compromise indicators appeared.

The investigation confirmed destructive database activity and ransom-note content. The note claimed that database data had been copied and demanded Bitcoin; however, completed data exfiltration is not asserted because the available telemetry does not prove it. This distinction is intentional and follows evidence-based incident-reporting practice.

## Scenario

1. I created a controlled VM-based environment and populated MySQL databases with synthetic data.
2. I monitored the environment and collected SQL, Microsoft Defender for Endpoint, Windows logon, and network-flow telemetry.
3. Investigation identified destructive MySQL activity, ransom-note tables, remote-authentication leads, and database availability impact.
4. I isolated the VM, rotated credentials, applied hardening measures, restored a verified backup, and validated the recovered environment.
5. I compared pre- and post-incident MDE live-response packages to assess host-level persistence, process, service, network, account, and policy changes.

## Confirmed Findings

- Destructive SQL statements affected the `alp_corp_dc`, `sakila`, and `world` databases.
- Ransom-note content was inserted into `RECOVER_YOUR_DATA` tables and included a Bitcoin demand, contact email, URL, and DATAID.
- Remote MySQL authentication and administrator RDP/network logons were identified as investigation leads.
- The MDE package comparison found no confirmed host persistence mechanism or malicious binary.
- The App Control user-mode state changed from `Audit` to `Off`; the responsible actor was not determined from available artifacts.
- Confirmed database IOCs were not found in readable MDE package text artifacts, limiting host-to-database attribution.

## Incident Response Lifecycle Demonstrated

| Phase | Work completed |
| --- | --- |
| Preparation | Built a controlled VM and MySQL environment; seeded synthetic data and prepared telemetry collection. |
| Detection and analysis | Reviewed MySQL authentication/query logs, MDE telemetry, Windows logons, and network analytics. |
| Containment | Isolated the affected VM to stop further access while preserving available evidence. |
| Eradication | Rotated credentials and hardened the VM and database access posture. |
| Recovery | Restored a verified backup and validated the recovered environment. |
| Lessons learned | Documented exposure, logging, credential, backup, and monitoring improvements. |

## Evidence Sources and Methods

- MySQL authentication and query logs
- Microsoft Defender for Endpoint telemetry: process, file, registry, network, and logon events
- Azure network traffic analytics
- Pre- and post-incident MDE live-response investigation packages
- KQL hunts for timeline reconstruction, IOC review, policy-change attribution, and follow-up validation

## Skills Demonstrated

- DFIR incident lifecycle management
- MySQL audit-log analysis and destructive-query investigation
- Microsoft Defender for Endpoint live-response package comparison
- KQL threat hunting and timeline reconstruction
- IOC extraction, validation, and negative-correlation analysis
- Evidence handling, confidence assessment, and professional incident reporting
- VM isolation, credential rotation, system hardening, backup restoration, and validation

## Reporting Discipline

The final report separates confirmed facts from suspicious leads and evidence gaps. It does not attribute the compromise to a specific actor, claim completed exfiltration, or assert a host-level persistence mechanism where the supplied artifacts do not support those conclusions.

## Repository Contents

- `Analysis of Breach- The Final Report- Anurag Paudel.pdf` - final portfolio report
- `The Final Report- Anurag Paudel.docx` - editable report source
- `README.md` - project overview and technical scope
- `.gitignore` - prevents raw logs, MDE packages, screenshots, and working artifacts from being published

## Evidence Handling

Raw investigation packages, telemetry exports, screenshots, and earlier report drafts remain local and are intentionally excluded from this repository. The environment used synthetic data and was intended only for controlled learning and portfolio demonstration.
