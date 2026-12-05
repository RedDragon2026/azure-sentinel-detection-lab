# Microsoft Sentinel Detection Lab

I used an Azure lab to develop a Kusto Query Language (KQL) query for investigating repeated Microsoft Entra ID sign-in failures. The first attempt exposed a troubleshooting issue with the query environment.

## Investigation scope

| Item | Scope |
| --- | --- |
| Intended log source | Microsoft Entra ID sign-in logs in an Azure Log Analytics workspace |
| Intended table | `SigninLogs` |
| Query window | Rolling 24 hours |
| Triage threshold | More than 10 failures for the same account and source IP |

## What happened

I entered the query in Azure Cloud Shell while it was running PowerShell. PowerShell tried to interpret `SigninLogs` as a command and returned a command-not-found error. It also returned parser errors on lines that began with a KQL pipe. That attempt produced no query results, so the available evidence supports a finding about where the query was run. The number of sign-in failures and whether they indicated suspicious activity remain unverified.

## Query to validate in Logs

This reconstruction uses the table, time window, result filter, and threshold visible in the original capture. Run it as a single query in the Logs editor for a workspace that receives Entra sign-in events.

```kusto
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != "0"
| summarize FailedAttempts = count(),
            FirstSeen = min(TimeGenerated),
            LastSeen = max(TimeGenerated)
    by UserPrincipalName, IPAddress
| where FailedAttempts > 10
| order by FailedAttempts desc
```

Each matching row would show the number of failures for an account and IP address, along with the earliest and latest event times. Review result descriptions, application names, and nearby successful sign-ins before deciding whether to escalate. If the query returns no rows, first check that `SigninLogs` contains recent events, then run the query without the threshold to see whether any failures fall below it.

[Microsoft Learn reference for the SigninLogs table](https://learn.microsoft.com/azure/azure-monitor/reference/tables/signinlogs)
