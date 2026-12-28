# Microsoft Sentinel SOC Detection & Incident Response Lab

## Purpose
A portfolio project to demonstrate KQL-based threat hunting, alert investigation, cross-table correlation, detection engineering and incident documentation. This is a lab project and must not be represented as work performed for a Cognizant client.

## Suggested lab architecture and tools
- Microsoft Sentinel workspace with Log Analytics.
- Microsoft Entra ID sign-in logs connected to Sentinel (`SigninLogs`).
- Windows Security Events connector / AMA or equivalent collection (`SecurityEvent`).
- Microsoft Defender XDR / Defender for Endpoint advanced hunting data where available (`DeviceProcessEvents`).
- Optional: Sysmon for richer endpoint process telemetry; Splunk for a parallel SPL exercise.
- MITRE ATT&CK Navigator or the ATT&CK website for technique mapping.
- GitHub repository for query files, screenshots with sensitive data removed, runbooks and a project write-up.

## Data sources and what they provide
| Data source | Sentinel / hunting table | Use |
|---|---|---|
| Entra ID sign-in logs | SigninLogs | Failed/successful sign-ins, IPs, applications, risk fields |
| Windows Security events | SecurityEvent | Failed logons (4625), account lockouts (4740), account activity |
| Defender for Endpoint | DeviceProcessEvents | Process execution, command line, device and account context |
| Optional common firewall/CEF logs | CommonSecurityLog | Network/security appliance events; fields vary by connector |
| Optional email telemetry | EmailEvents | Message sender, recipient, delivery and threat classification where licensed/connected |

## Detection scenarios and ATT&CK mapping
| Scenario | Query | ATT&CK mapping | Analyst purpose |
|---|---|---|---|
| Password-spray pattern across multiple accounts | 01 | T1110.003 – Password Spraying | Identify one source IP trying many identities |
| Failed sign-ins followed by a success | 02 | T1110 – Brute Force; T1078 – Valid Accounts (context-dependent) | Prioritize possible account compromise |
| Suspicious PowerShell command-line indicators | 03 | T1059.001 – PowerShell | Review encoded or download/execute-like command patterns |
| Risky identity event followed by endpoint process activity | 04 | T1078 – Valid Accounts; T1059 – Command and Scripting Interpreter (context-dependent) | Pivot between identity and endpoint telemetry |
| Failed logons and account lockouts | 05 | T1110 – Brute Force (context-dependent) | Identify repeated authentication failures and affected hosts/accounts |

ATT&CK mappings are hypotheses for triage, not automatic conclusions. Validate against the behaviour and surrounding evidence before assigning a technique.

## Investigation workflow
1. Validate the alert: confirm time range, entity, severity, source table and whether the event is expected.
2. Scope the activity: pivot on user, IP, device, application, process, hash and related events.
3. Correlate evidence: compare identity, endpoint, Windows and network records; establish a timeline.
4. Assess impact: identify affected accounts/devices, successful access, privilege level and potential lateral activity.
5. Decide and document: close as benign/false positive, continue investigation, or escalate under the organization's process.
6. Recommend response: account/session protection, endpoint isolation, IOC blocking or remediation only when authorized and supported by evidence.
7. Tune detections: adjust thresholds, exclusions and entity mapping based on validated results; document false-positive impact.

## Safe test plan
Use a dedicated lab tenant and test endpoints only. Generate benign test telemetry using test accounts and controlled, non-destructive simulations. Do not run tests against employer, client or public systems without written authorization. Capture screenshots of the query, result rows, incident timeline and rule configuration, with tenant IDs, email addresses, IPs and other personal data redacted.

## What to publish in GitHub
- `README.md` (this document, updated with your actual setup).
- `Sentinel_KQL_Hunting_and_Detection_Examples.kql`.
- Sanitized screenshots of tables, queries, analytic rules and investigation timeline.
- A short incident report per scenario: alert, evidence, scope, conclusion, action/recommendation and lessons learned.
- A section listing which data sources you actually connected and which scenarios you successfully tested.

## Important accuracy note
The KQL file contains example queries and expected investigative use. Table availability, schema and optional fields depend on your Sentinel connectors, licensing and workspace configuration. Validate each query in your own environment and revise field names if needed. Do not claim that a query was deployed, generated a detection, or found a threat until you have run it and retained evidence.
