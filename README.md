# Nordbank Demo

I built and operated an AI platform on Google Cloud for a fictional Nordic retail bank. **All customer, transaction and policy data is synthetic.**

[Explore the system architecture and test results in Claude](https://claude.ai/artifact/Bk1UCL71pagjhMzh1FpBCm)

## What the platform does

- **Staff support** — Agents retrieve policies in five languages, check citations, triage requests and draft replies. Actions that affect customers require human approval.
- **Linux operations** — Agents discover services, triage logs, monitor the health of Red Hat Enterprise Linux servers and investigate incidents. A separate agent recommends remediation steps for an operator to review.
- **Data and machine learning** — A pipeline processes data with Dataproc and BigQuery. I used BigQuery ML to compare a fraud model with existing rules.

## How I tested it

I ran release checks against the live model and monitored latency, errors and service-level objectives. The bank service passed 73 of 73 release checks, with a 95th-percentile latency of 2.4 seconds against a six-second target. In a separate test across ten RHEL containers, the fleet agents identified both unapproved services planted for the test.

I also replayed a simulated incident twice, changing just one log citation in a scripted model reply. With a valid citation, the service accepted all six findings. With an invented citation, it rebuilt all six from rules. Both runs left two rollback proposals and a security ticket for human review.

The platform uses Cloud Run, Vertex AI, Gemini Enterprise, Model Armor and Sensitive Data Protection in EU regions. It removes personal data and screens prompts before model calls. Cloud Build and Cloud Monitoring support deployment, alerting and automatic rollback.

