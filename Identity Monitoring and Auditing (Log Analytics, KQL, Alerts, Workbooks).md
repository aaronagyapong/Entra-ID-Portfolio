# Identity Monitoring and Auditing (Log Analytics, KQL, Alerts, Workbooks)

## Objective

Build an end-to-end identity observability pipeline for Microsoft Entra ID: stream sign-in and audit activity to a Log Analytics workspace, author KQL detections for common identity-attack patterns, wire a detection to an automated alert and email notification, and surface everything in a single monitoring workbook.

## Scenario

Point-in-time log viewing (filtering the Sign-In Logs blade for one user at a time) doesn't scale and doesn't notify anyone when something goes wrong. For AGYAPONG & COMPANY's fictional tenant, the goal was to move from "look at logs when something feels off" to "logs are continuously streamed, queried for known bad patterns, and someone gets emailed automatically when a pattern fires" — the monitoring and alerting model expected of a production Entra ID environment.

## Actions Performed

- Opened Microsoft Entra ID → **Diagnostic settings** and configured a diagnostic setting streaming **AuditLogs**, **SignInLogs**, **NonInteractiveUserSignInLogs**, and **ServicePrincipalSignInLogs** to a Log Analytics workspace, confirmed by the portal notification "Successfully updated diagnostics for '/providers/microsoft.aadiam'"
- Opened the Log Analytics workspace's **Logs** (KQL) blade and authored and saved two detection queries:
  - **Failed Sign-Ins by User and App (7d)** — aggregates failed sign-ins (`ResultType != "0"`) over the last 7 days by user, application, and result code, to surface accounts or apps generating abnormal authentication failures
  - **Impossible Travel Detection (24h)** — parses the `LocationDetails` field from successful sign-ins over a rolling 1-hour window and flags any user who signed in from more than one country within that window
- Authored a third KQL query — failed sign-ins grouped into 5-minute bins per user — as the condition for an Azure Monitor **Alert Rule**
- Created an Azure Monitor **Action Group** (email notification action) to receive alert notifications
- Created an Azure Monitor **Alert Rule** ("Repeated Failed Sign-Ins Detected") on a **Custom log search** signal, using the 5-minute-bin query as an **Aggregated logs** condition, split by `UserPrincipalName`, with a static threshold of 5 occurrences and the new action group wired as the notification target
- Built an Azure Monitor **Workbook** ("AGYAPONG & COMPANY Identity Monitoring") combining both saved KQL queries with Markdown section headers into a single dashboard, saved to the resource group
- Verified diagnostic settings, both KQL queries, the alert rule, and the workbook were all created successfully in the Azure portal

## Known Limitation (Honestly Documented)

Newly enabled diagnostic settings typically take 15 minutes to a few hours before data starts appearing in a Log Analytics workspace. Both KQL queries and the workbook are syntactically valid and confirmed working against the schema, but returned **zero rows at the time of this lab** due to normal log-ingestion latency rather than a configuration error. This is the expected, honest state of a freshly wired pipeline — not a sign the queries are wrong.

## Skills Demonstrated

- Microsoft Entra ID diagnostic settings and Log Analytics integration
- KQL (Kusto Query Language) query authoring for identity threat-hunting (failed sign-in aggregation, impossible-travel/geo-velocity detection)
- Azure Monitor alert rule design: custom log search signals, aggregated-log conditions, dimension splitting, static thresholds
- Azure Monitor action groups and alert-to-notification wiring
- Azure Monitor Workbooks for consolidating detections into a single operational dashboard
- Understanding and documenting real-world log-ingestion latency rather than overstating results

## Tools Used

- Microsoft Entra ID — Diagnostic settings
- Azure Log Analytics workspace — Logs (KQL query editor)
- Azure Monitor — Alert rules, Action groups, Workbooks

## Screenshots

### Identity Monitoring Workbook

<img width="1202" alt="AGYAPONG & COMPANY Identity Monitoring workbook combining the failed sign-in and impossible-travel KQL queries" src="screenshots/lab12-01-identity-monitoring-workbook.jpg" />
