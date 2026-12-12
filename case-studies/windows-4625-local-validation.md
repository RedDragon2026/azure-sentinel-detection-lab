# Windows authentication failure detection — local validation

Date: December 12, 2026. Author: Francisco Padilla.

## Objective
Validate Windows authentication telemetry at its source before cloud integration.

## Engineering journey
An Azure Log Analytics workspace in East US was verified. Azure VM deployment attempts encountered capacity and subscription quota restrictions. The test was moved to an existing Windows workstation to avoid additional compute costs. No successful Azure VM deployment or Windows cloud ingestion was verified.

## Method
Verified Logon auditing was set to Success and Failure. Used PowerShell and the Windows LogonUser API to make five controlled interactive authentication attempts against a nonexistent test account. Queried the Security log with Get-WinEvent for Event ID 4625, parsed event XML and grouped by target account. A batch threshold of five failures was applied to events from the test start time.

## Observed results
| Metric | Result |
|---|---|
| Controlled attempts | 5 |
| Failed authentication responses | 5 (Win32 error 1326) |
| Matching security events | 5 |
| Logon type | 2 (interactive) |
| Status | 0xC000006D |
| Substatus | 0xC0000064 (user does not exist) |
| Detection | Repeated Authentication Failures |
| Additional local testing cost | $0 |

All five events were recorded at 03:10:39 local time. The 100% capture rate applies only to this controlled test, not production coverage.

## Limitations and next steps
This is a local batch analysis, not a continuous SIEM alert or proof of malicious activity. Azure Windows event ingestion, KQL detection and actual Azure charges remain unverified. Future work: supported agent onboarding, filtered event collection, time-windowed KQL detection and alert validation.

No credentials, subscription identifiers or host identifiers are included in this case study.

Secure by design. Validated through practice. Sanitize Sensitive Data.
