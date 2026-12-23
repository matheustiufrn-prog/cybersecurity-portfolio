# Linux Authentication Log Investigation

**Status:** In progress  
**Category:** Defensive security / SOC investigation

## Objective

Practice a basic SOC workflow by reviewing Linux authentication events, identifying noteworthy activity, and documenting evidence and conclusions.

## Scope and safety

This project uses synthetic or sanitized log data. Do not upload real usernames, IP addresses, hostnames, passwords, tokens, or other sensitive information.

## Investigation workflow

1. Identify the log source and time range.
2. Review successful and failed authentication events.
3. Group events by account, source address, and time.
4. Look for unusual patterns, such as repeated failures or unexpected successful logins.
5. Record evidence, limitations, and recommended defensive actions.
6. Write a concise incident report.

## Planned deliverables

- `sample_auth.log` — synthetic sample events.
- `analyze_auth.py` — Python script to summarize authentication activity.
- `findings.md` — investigation findings and evidence.
- `incident-report.md` — final report with timeline, impact assessment, and recommendations.

## How to reproduce

Instructions and sample data will be added as the project is developed.

## Important

This is a learning exercise, not evidence of a real compromise. Findings must be validated in context before being treated as an incident.
