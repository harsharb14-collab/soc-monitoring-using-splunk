# Detection Logic and SOC Triage

## Detection: repeated failed SSH logins
The example searches extract username and source IP from Linux-style SSH authentication messages, aggregate failures, and surface repeated attempts.

### Analyst triage
1. Confirm the time range and that the events are from the expected host and sourcetype.
2. Review the source IP, targeted usernames, attempt count, and event timestamps.
3. Check whether the source is an approved scanner, jump host, VPN, or known administrative system.
4. Look for a subsequent successful login from the same source and username.
5. Correlate with endpoint, firewall, VPN, and identity logs where available.
6. Escalate according to the organization's incident-response process if activity is unauthorized.

## False positives and limitations
- Failed logins can result from mistyped passwords, stale services, or authorized vulnerability scans.
- A small sample cannot establish a reliable baseline.
- The sample does not include geolocation, asset criticality, MFA status, or endpoint telemetry.
- The success-after-failures SPL is a starter hunting query; validate its behavior against your Splunk version and event ordering before using it as an alert.

## Recommended improvements
- Add asset and identity context through lookups.
- Tune thresholds using normal authentication baselines.
- Correlate with MFA failures and privileged-account activity.
- Document severity, owner, escalation path, and response SLA.
- Test detections with additional benign and simulated events.
