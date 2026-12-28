# Cybersecurity Portfolio

This folder contains portfolio projects demonstrating SOC analysis and vulnerability-management reporting.

## Projects

### 1. Microsoft Sentinel SOC Detection & Incident Response Lab
- `README_Sentinel_SOC_Lab.md` — lab overview, intended data sources, workflow and validation notes.
- `Sentinel_KQL_Hunting_and_Detection_Examples.kql` — example KQL hunting and detection queries.
- `SOC_Investigation_Report_Template.md` — reusable incident investigation report template.
- `PORTFOLIO_PACK_INDEX.md` — portfolio pack index and usage notes.

**Validation note:** KQL files are examples/templates. Validate table names, columns, connectors and query results in an authorized Sentinel workspace before describing them as tested detections. They are not claimed as production-tested.

### 2. Vulnerability Management Assessment
- [`Vulnerability_Management_Assessment_Project.md`](./Vulnerability_Management_Assessment_Project.md) — completed written assessment based on a sample IT environment.

The assessment covers five sample findings, CVSS-based severity review, an impact × likelihood risk model (with assumptions stated), remediation owners and target timelines, comparison of Nessus/Qualys/Rapid7, and verification planning.

**Evidence note:** This is a completed sample-environment assessment/report. It does not claim that live scanner scans were executed, assets accessed, fixes applied or rescans performed.

## Safe portfolio practices

Do not publish customer data, credentials, tokens, internal hostnames, personal data or confidential incident details. Add sanitized screenshots and actual test results only after running the exercises in an authorized lab.
