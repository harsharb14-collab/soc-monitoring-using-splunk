# SOC Monitoring Using Splunk

**Project by Harsha Bidarakoppa**

A defensive SIEM lab demonstrating how to ingest sample authentication events, write Splunk Search Processing Language (SPL) searches, identify repeated failed logins, and create a basic monitoring workflow.

> **Lab scope:** The included events are synthetic training data. This project does not monitor a real network or claim to detect live attacks.

## Objectives
- Understand a basic log-monitoring workflow.
- Search authentication events using SPL.
- Identify repeated failed logins and successful logins.
- Summarize activity by source IP and username.
- Document alert logic, triage steps, and limitations.

## Repository structure
- `data/sample_auth.log` — fictional Linux-style authentication events.
- `spl/failed_login_search.spl` — failed-login search.
- `spl/repeated_failures_by_source.spl` — aggregation by source IP.
- `spl/success_after_failures.spl` — searches for successful logins after failures.
- `spl/authentication_overview.spl` — event overview.
- `docs/lab_setup.md` — how to load the sample data.
- `docs/detection_and_triage.md` — detection logic and analyst workflow.

## Lab setup
1. Install Splunk Enterprise or use an authorized Splunk training environment.
2. Create an index named `soc_lab`.
3. Upload `data/sample_auth.log` as a file-based input.
4. Set source type to `linux_secure` (or use the sourcetype configured for your input).
5. Set the index to `soc_lab`.
6. Run the searches in the `spl/` folder, adjusting index and sourcetype if needed.

## Example detection
The repeated-failures search groups failed authentication events by source IP and username over a 10-minute window. The threshold is a demonstration value and should be tuned to the environment.

## Tools and concepts
Splunk, SPL, SIEM, authentication logs, event aggregation, detection logic, alert triage.

## Evidence and honesty
This repository includes SPL and synthetic logs, not screenshots or exports from a live Splunk instance. Add your own screenshots after running the lab in your own environment.

## Disclaimer
For authorized defensive learning only. The dataset is fictional and contains documentation-only IP addresses.
