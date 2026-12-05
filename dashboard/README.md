# Dashboard Studio configuration notes
Dashboard: SOC Security Monitoring Dashboard. Private, dark theme, Grid layout, tab Security Overview. Global Time Range uses the dashboard default; search refresh off for the initial metric. Final historical verification used Last 7 days on December 5, 2026.

| Row | Panel | Visualization | Search file |
|---|---|---|---|
| 1 | Total Security Events | Single value, #38BDF8 | dashboard-total-events.spl |
| 1 | Successful Authentications | Single value, #22C55E | dashboard-successful-auth.spl |
| 1 | Failed Authentications | Single value, #EF4444 | dashboard-failed-auth.spl |
| 2 | Authentication Activity Over Time | Line | dashboard-auth-trends.spl |
| 2 | Security Event Distribution | Bar | dashboard-event-distribution.spl |
| 3 | Potential Brute-Force Activity | Table | dashboard-brute-force.spl |
| 4 | Account Management Activity | Table | dashboard-account-management.spl |

All searches are in `../detection-queries/`. Use black panel backgrounds and the shared global time range. The final screenshot shows 53,966 security events, 1,761 successful authentication events and 13 failures. Two accounts met the brute-force threshold (five each). These are event counts, not unique users or confirmed attacks.

**Export limitation:** The actual Dashboard Studio JSON was not supplied. These notes and SPL files document the observed configuration; they are not an exported dashboard. Export the source from the running Splunk instance and sanitize it before adding it here.
