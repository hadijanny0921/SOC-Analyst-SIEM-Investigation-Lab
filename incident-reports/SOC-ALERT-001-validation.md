# Automated alert validation
On December 3, 2026, five intentionally failed authentications against SOC-AlertTest were generated in the local lab. Splunk recorded scheduled triggers at 22:20, 22:25 and 22:30 EST. The inspected 22:30 search window (22:15–22:30) returned five failures for SOC-AlertTest. Overlapping windows likely caused the repeated triggers. A 15-minute throttle keyed on host and target account was subsequently configured; its suppression behavior was not independently retested. The temporary account was deleted and its absence verified.

[Trigger history](../screenshots/06-Security-Alerts-and-Dashboard/07-Successful-Automated-Alert-Triggers.png) · [Results](../screenshots/06-Security-Alerts-and-Dashboard/08-Automated-Alert-Investigation-Results.png)
