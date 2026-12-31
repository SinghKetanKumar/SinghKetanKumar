# Ketankumar Singh

**Senior Software Engineer · Ex-Assistant Manager · .NET, Azure Integration & AI FDE**  
Mumbai, India · Available immediately · [Connect on LinkedIn](https://www.linkedin.com/in/ketankumar-singh-aa731a156/)

I build APIs and workflows for financial services, insurance and government teams. As an Assistant Manager at Motilal Oswal, I tuned SQL Server queries to cut advisor dashboard load time **from five minutes to 90 seconds**, a 70% reduction.

**23 projects · 256 local checks**  
[Core architecture guide · 8 scenarios across the first 5 projects →](https://github.com/SinghKetanKumar/AzureHTTPTrigerFunction/blob/main/PORTFOLIO.md)

## Technical leadership & system design

I’m interested in technical lead and engineering management roles. My experience includes mentoring junior developers, reviewing code and working with QA on release readiness. These independent projects show how I approach two team decisions.

- [Should a payment release proceed?](https://github.com/SinghKetanKumar/mern-release-review) React, Express, Node.js and an optional MongoDB store. Two reviewers can open the same decision, but a stale save gets a conflict instead of overwriting the latest review.
- [What can the team commit to?](https://github.com/SinghKetanKumar/vue-sprint-capacity) Vue.js sprint planning. Change the support reserve or available staffing and see what slips, which dependencies block work and where capacity remains.

## Forward deployed engineering · Fieldwork

[Try three business workflows](https://singhketankumar.github.io/fde-workflow-lab/) · [Read the discovery questions and pilot plan](https://github.com/SinghKetanKumar/fde-workflow-lab) · [24 decision tests](https://github.com/SinghKetanKumar/fde-workflow-lab/blob/main/decisions.test.js)

When should automation hand a case back to a person? Change a supplier’s data access, flag a duplicate invoice or give a CRM ticket two conflicting requests. Each example shows who takes over and why.

## Azure data engineering

| Business question | Implementation | Verification |
|---|---|---|
| [Can finance report a settlement batch after a partial copy?](https://github.com/SinghKetanKumar/adf-settlement-reconciliation) | Azure Data Factory and Azure SQL reconcile captures and refunds before advancing the reporting checkpoint. | 12 offline checks |
| [Can a late event reopen a closed insurance claim?](https://github.com/SinghKetanKumar/databricks-claims-lakehouse) | Azure Databricks notebook with PySpark and Delta Lake. Conflicting revisions go to quarantine before reserve totals are calculated. | 9 local Spark tests |

## Featured project · CivicFlow

[Try the scrutiny desk](https://singhketankumar.github.io/civicflow-department-scrutiny/) · [Explore the architecture](https://github.com/SinghKetanKumar/civicflow-department-scrutiny) · [See the test results](https://github.com/SinghKetanKumar/civicflow-department-scrutiny/blob/main/TEST-RESULTS.txt)

Return a sample income certificate application for missing evidence, resubmit it and trace the decision in the message outbox. Switch between Revenue, Skill, GSD and SWR to compare review checklists.

The browser demo uses synthetic records. The local Node.js service saves each decision and its outgoing messages together in SQLite. Kafka records the audit trail, Azure Service Bus routes department work and RabbitMQ carries notifications when connected.

[![CivicFlow department queues and review panel](https://github.com/SinghKetanKumar/civicflow-department-scrutiny/blob/main/preview.png?raw=true)](https://singhketankumar.github.io/civicflow-department-scrutiny/)

## Engineering portfolio

These independent projects use synthetic data. Each starts with a business problem and shows how the system handles failure.

| What happens when… | Implementation | What to inspect |
| --- | --- | --- |
| ERP capacity drops while CRM is healthy? | [Hybrid integration](https://github.com/SinghKetanKumar/azure-hybrid-integration-resilience) | Isolate a slow partner and calculate how long 12,000 queued events take to drain. [14 checks](https://github.com/SinghKetanKumar/azure-hybrid-integration-resilience/blob/main/TEST-RESULTS.txt) |
| An audit file is missing or SAP stops responding? | [Workflow reconciliation](https://github.com/SinghKetanKumar/azure-workflow-reconciliation) | Distinguish a delayed receipt from a missing write before replay. [17 checks](https://github.com/SinghKetanKumar/azure-workflow-reconciliation/blob/main/TEST-RESULTS.txt) |
| A payment succeeds but the response is lost? | [Checkout recovery](https://github.com/SinghKetanKumar/transactional-outbox-recovery) | Replay a charge and recover a refund without duplicating either operation. |
| One courier falls behind? | [Service Bus routing](https://github.com/SinghKetanKumar/azure-service-bus-dispatch-router) | Isolate consumers, preserve order and plan for backlog recovery. |
| A team migrates from Consumption to Standard? | [Logic Apps migration](https://github.com/SinghKetanKumar/AzureHTTPTrigerFunction) | Compare workflow contracts and review the cutover plan. |
| A caller cannot wait for audit logging? | [Asynchronous audit](https://github.com/SinghKetanKumar/azure-apim-logic-apps-async-audit) | Transform XML at the gateway and separate acceptance from completion. |
| Two partners request different shipping options? | [APIM catalogue gateway](https://github.com/SinghKetanKumar/azure-apim-catalog-gateway) | Check token claims before cache lookup and investigate gateway timeouts. |

## Ten runnable design labs

Each lab includes a proposed Azure architecture, a Node.js implementation and six local tests. Run `node --test index.test.mjs` in any lab. The examples use synthetic data and run offline.

| Design decision | Explore the code |
| --- | --- |
| Protect batch and streaming data from partial processing | [Blob manifest validation](https://github.com/SinghKetanKumar/azure-blob-manifest-gate) · [Event Hubs checkpoints](https://github.com/SinghKetanKumar/azure-event-hubs-checkpoint) |
| Decide when a human must authorize an action | [Durable approvals](https://github.com/SinghKetanKumar/azure-durable-approval-clock) · [AI action review](https://github.com/SinghKetanKumar/azure-agent-action-review) |
| Preserve client compatibility and avoid lost updates | [APIM contract changes](https://github.com/SinghKetanKumar/azure-apim-contract-review) · [Cosmos DB edits](https://github.com/SinghKetanKumar/azure-cosmos-edit-conflicts) |
| Classify uncertain writes and verify settlement amounts | [Logic Apps triage](https://github.com/SinghKetanKumar/azure-logic-apps-failure-triage) · [Settlement matching](https://github.com/SinghKetanKumar/azure-settlement-matcher) |
| Check private connectivity evidence and evaluate a rollout | [Private Function readiness](https://github.com/SinghKetanKumar/azure-functions-private-readiness) · [Canary analysis](https://github.com/SinghKetanKumar/azure-monitor-canary-gate) |

## Work with business teams

- **Financial services** — Integrated portfolio and bond APIs and built Vertex AI agents that retrieve information for advisors inside their CRM.
- **Government services** — Built pension sign-in and digital life certificate APIs with OTP expiry, retry controls and token refresh.
- **Insurance** — Developed policy endorsement APIs, reviewed code and mentored junior engineers at Clover Infotech.

**Core tools**  C# · ASP.NET Core · Angular · SQL Server · PostgreSQL · Azure Functions · Logic Apps · Service Bus · API Management

**Microsoft Certified**  Azure Fundamentals (AZ-900) · Azure Data Fundamentals (DP-900)

I’m open to senior .NET, Azure Integration Lead, Technical Lead and Forward Deployed Engineer roles across India and remotely. [Message me on LinkedIn](https://www.linkedin.com/in/ketankumar-singh-aa731a156/) · [View my QTrip frontend demo](https://qtripstatic-ketankumar.vercel.app)
