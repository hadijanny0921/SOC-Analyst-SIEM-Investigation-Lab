# SPL searches
These are transcriptions of the lab searches, not exports of saved Splunk objects. Run against `windows_security` with Windows text-format security logs. Use a historical range covering December 3, 2026 for the original simulations. The regex assumes English-language event text; the fixed 15-minute dashboard bins differ from the rolling alert window.

## Alert settings
- SOC-ALERT-001 - Potential Brute Force; scheduled cron `*/5 * * * *`; last 15 minutes.
- Trigger when result count > 0; for each result; Add to Triggered Alerts; Medium; expires 24 hours.
- Throttle: 15 minutes on `host,Target_Account`. Configured after testing; suppression not independently validated.
