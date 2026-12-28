# Cybersecurity SOC Portfolio

This folder contains a starter portfolio for demonstrating Security Operations Center (SOC) analysis skills.

## Contents

- `README_Sentinel_SOC_Lab.md` — lab overview, intended data sources, workflow, and validation notes.
- `Sentinel_KQL_Hunting_and_Detection_Examples.kql` — example KQL hunting and detection queries.
- `SOC_Investigation_Report_Template.md` — reusable incident investigation report template.
- `PORTFOLIO_PACK_INDEX.md` — portfolio pack index and usage notes.

## Important validation note

The KQL files are examples/templates. Validate table names, columns, connectors, and query results in your own Microsoft Sentinel workspace before describing them as tested detections. Do not include real customer data, credentials, tokens, internal hostnames, or confidential incident details in a public repository.

## Suggested evidence to add after running the lab

1. Sanitized screenshots of connected data sources and tables.
2. Query results using synthetic or public test data.
3. A sample investigation report with all sensitive details removed.
4. Notes describing the detection logic, false-positive considerations, and MITRE ATT&CK mapping.

This repository content is a learning portfolio and does not claim that the example queries have been executed in a production environment.
