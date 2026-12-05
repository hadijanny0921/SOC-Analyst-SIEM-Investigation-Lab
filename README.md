# SOC Analyst & SIEM Investigation Lab
A hands-on Windows security monitoring project I built using Splunk Enterprise to practice log ingestion, SPL detection engineering, alert triage and incident investigation.

![Completed SOC monitoring dashboard](screenshots/06-Security-Alerts-and-Dashboard/13-Completed-SOC-Monitoring-Dashboard.png)

## Results
| Metric | Observed result |
|---|---:|
| Windows security events (7-day dashboard range) | 53,966 |
| Successful authentication events | 1,761 |
| Failed authentication events | 13 |
| Controlled failed authentication events | 10 |
| Simulated investigations / saved reports | 3 / 3 |
| Automated alert triggers during validation | 3 |
| Dashboard panels | 7 |

Counts were observed on December 5, 2026; rolling time ranges can change them. All simulations were authorized and performed on a local Windows lab; these results do not represent real-world compromises.

## Environment and workflow
Windows 11 → Windows Security Event Log → Splunk Enterprise (`windows_security` index) → SPL reports, scheduled alert, Dashboard Studio. I configured local Windows Security log ingestion and a dedicated 5 GB events index, inspected security events, then built investigation reports and a scheduled detection. I used PowerShell and Windows account management commands for controlled testing and removed the temporary accounts and group afterward.

## Investigations
| Case | Scenario | Evidence |
|---|---|---|
| SOC-001 | Five failed authentications | [Report](incident-reports/SOC-001.md) |
| SOC-002 | Failed logons followed by successful authentication | [Report](incident-reports/SOC-002.md) |
| SOC-003 | Account creation, group membership and cleanup | [Report](incident-reports/SOC-003.md) |
| SOC-ALERT-001 | Scheduled brute-force alert validation | [Validation](incident-reports/SOC-ALERT-001-validation.md) |

## Detection engineering
I used Event ID 4625, regex field extraction, aggregation by target account and host, and a five-failure threshold. The alert ran every five minutes over a rolling 15-minute window. I verified automatic triggers and investigated the matching result. I then configured a 15-minute per-account/host throttle; suppression was not independently tested. The dashboard uses fixed 15-minute bins, which can differ from the rolling alert results.

[Reusable SPL queries](detection-queries/) · [Dashboard configuration notes](dashboard/) · [Sanitized screenshots](screenshots/)

## Limitations and lessons learned
- Failed logons alone do not prove malicious activity; successful logons after failures are an investigation lead, not proof of compromise.
- Group membership changes in this lab did not grant administrator privileges.
- The detection regex assumes the observed English Windows event format.
- The Dashboard Studio JSON configuration is included in the dashboard folder, allowing the monitoring dashboard to be recreated in a compatible Splunk Enterprise environment.
- Screenshots are sanitized copies of lab evidence; test account labels are intentionally retained. No raw log export or credentials are included.

Before starting this project, I had limited hands-on experience with Splunk. Building this lab helped me understand how Windows security events can be used to investigate suspicious activity. One of the most useful lessons was learning why overlapping search windows can generate repeated alerts and how alert throttling can help reduce alert fatigue. I also learned that failed authentication attempts do not necessarily indicate an actual security incident.
