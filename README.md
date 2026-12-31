# Nordbank Demo · AI services on Google Cloud

I built a policy assistant covering five languages and Linux incident tools for a fictional Nordic bank. All customer, transaction and policy data is synthetic. A Swedish question about a customer in Finland exposed a retrieval error. The search found the right topic but ranked the wrong country’s policy first.

The correct national policy ranked first on **8 of 8** country-specific test questions, up from 4 of 8.

[**Compare the three cloud architectures in Claude**](https://claude.ai/artifact/Bk1UCL71pagjhMzh1FpBCm)<br>
[**Google Cloud design and interactive retrieval example**](https://claude.ai/artifact/D5hWWH4TP6qigvdP5VCY12)

To try the live service, open the Google Cloud design, choose **Open the Google Cloud demo**, then select **Nordbank Policy Assistant**. Use fictional data only.

## Cloud services and vendors

**Google Cloud · 23 services and capabilities in the main implementation, plus 3 in separate experiments.** The 26 entries below follow the numbered inventory in the Google Cloud design. They cover the full project, including deployment and monitoring.

| Area | Count | Google Cloud services and capabilities |
|---|---:|---|
| Chat, retrieval and safety | 6 | Cloud Run, Gemini Enterprise, Vertex AI, Model Armor, Sensitive Data Protection, IAM |
| Fleet operations and analytics | 7 | Vertex AI Agent Engine, BigQuery with BigQuery ML, Cloud Storage, Dataproc Serverless, Vertex AI Model Registry, Vertex AI Gen AI evaluation service, Compute Engine |
| Delivery and operations | 10 | Cloud Build, Artifact Registry, Cloud Logging, Cloud Monitoring, Cloud Trace, Error Reporting, Managed Service for Prometheus, Pub/Sub, Security Command Center, Cloud Billing budgets |
| Separate experiments | 3 | Vertex AI RAG Engine, GKE Autopilot, Cloud NAT |

Gemini runs through Vertex AI. The Azure and AWS implementations have their own service counts.

## Why the country matters

> Hur snabbt får en kund i Finland ett ersättningskort?

“How quickly will a customer in Finland receive a replacement card?” Searching with the Swedish question alone ranked Sweden’s five-day rule first. The Finnish policy allows four banking days.

I filtered eligible policies by country, then ranked passages using both the question and its English translation. The 4 December 2026 comparison covered 22 policy files and 20 questions.

| Retrieval measure | Question alone | Country filter and bilingual search |
|---|---:|---:|
| Correct national version ranked first | 4 of 8 | 8 of 8 |
| Median retrieval time across all 20 questions | 154 ms | 902 ms |

I accepted the extra retrieval time because the wrong deadline changes the advice a customer receives. Python also checks that the policy IDs in the answer agree with the declared citations and that the cited passages contain the stated numbers.

## What happens when the model gets the evidence wrong?

I replayed a Linux incident with **1,570 synthetic log lines**. Python grouped them into seven patterns and quarantined one containing instructions. I then changed a single evidence ID in a scripted model reply.

| Replay | Outcome |
|---|---|
| Valid log reference | The service accepted all six findings. |
| Invented log reference | Rules rebuilt all six findings from the screened evidence. |

Both runs left two rollback proposals and a security ticket for an operator to review. A separate test on ten Red Hat Enterprise Linux containers detected both unapproved services I planted.

## Handling an interrupted chat

I tested a connection that ends after a text fragment, before the service confirms completion. The local widget discards the incomplete answer. If the editor is empty, it restores the original question for review. A new draft stays intact. A retry requires the visitor to submit again.

## How I built and tested it

- **Chat and retrieval.** A Cloud Run website and Gemini Enterprise call private agents over Agent2Agent. Vertex AI provides Gemini and multilingual embeddings. Sensitive Data Protection redacts personal data, and Model Armor screens requests and replies.
- **Operations.** BigQuery reduces fleet evidence before generation. I also used Dataproc and BigQuery ML to compare a fraud model with existing rules. Cloud Monitoring and Pub/Sub support a separate automatic rollback for newly released API revisions.
- **Release checks.** The bank service passed 73 of 73 checks against the live model on 4 December 2026. Its 95th-percentile latency was 2.4 seconds against a six-second target.
- **AI-assisted development.** I configured a Claude Code agent to compare technical claims with release records. I turned citation failures into regression tests and added credential scans for the frontend source and compiled widget.

