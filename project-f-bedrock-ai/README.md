# Project F — Bedrock AI API

## Overview

A serverless AI chat API built on AWS, extending the Project D CRUD foundation with
Amazon Bedrock integration. Provisioned entirely with Terraform.

Supports natural-language conversation via Claude Haiku 4.5, persistent chat history,
content moderation via Bedrock Guardrails, and Bedrock-specific observability through
CloudWatch custom metrics.

Designed for Infrastructure as Code reproducibility — `terraform destroy` followed by
`terraform apply` recreates the entire stack from scratch with no manual steps.

---

## Architecture

```
Client
  │
  ▼
API Gateway (REST)
  │  /ask        POST  → AI chat (Bedrock Claude Haiku 4.5)
  │  /items      GET / POST
  │  /items/{id} GET / PUT / DELETE
  ▼
Lambda (Python)
  ├── Amazon Bedrock Runtime  ← Claude Haiku 4.5 (jp.anthropic)
  │     └── Bedrock Guardrails (content filtering)
  ├── DynamoDB  ← items table (CRUD)
  └── DynamoDB  ← chat_history table (TTL: 30 days)
        │
        └── CloudWatch
              ├── Custom Metrics (bedrock_latency_ms, token counts, guardrail blocks)
              ├── Metric Filters & Alarms → SNS → Email
              └── Log Groups (Lambda + API Gateway access logs)
```

---

## Phases

| Phase | Branch | Feature | Status |
|-------|--------|---------|--------|
| Phase 0 | `f-phase0-env-restore` | Environment restore from Project D; fix Lambda `$LATEST` wiring | ✅ Complete |
| Phase 1 | `f-phase1-bedrock-setup` | Bedrock integration — `/ask` endpoint with Claude Haiku 4.5 | ✅ Complete |
| Phase 2 | `f-phase2-endpoint-design` | DynamoDB chat history, TTL, improved error handling | ✅ Complete |
| Phase 3 | `f-phase3-guardrails` | Bedrock Guardrails for content filtering (hate / violence / PII) | ✅ Complete |
| Phase 4 | `f-phase4-observability` | CloudWatch custom metrics for Bedrock latency and token usage | ✅ Complete |
| Phase 5 | `f-phase5-rag` | RAG via Bedrock Knowledge Base | ⛔ Scoped out — see below |

### Why Phase 5 (RAG) was scoped out

The Knowledge Base was created using Bedrock's **MANAGED vector store type**, which turned out to have significant API restrictions:

| API | Result |
|-----|--------|
| `retrieve()` | `ValidationException: This operation is not supported for managed knowledge bases` |
| `retrieve_and_generate()` | `ValidationException: This operation is not supported for managed knowledge bases` |
| Console test panel | ✅ Works (uses `AgenticRetrieveStream` internally) |

The console test panel works because it uses `AgenticRetrieveStream`, a streaming API exclusive to MANAGED-type Knowledge Bases that is not exposed via the standard boto3 `bedrock-agent-runtime` client used in Lambda.

The two paths forward were:
- **Option A**: Recreate the KB as a `VECTOR_STORE` type (OpenSearch Serverless) — standard `retrieve()` would work, but adds OpenSearch Serverless cost and setup time
- **Option B**: Implement `AgenticRetrieveStream` in Lambda — more complex streaming architecture required

After weighing the learning value against the additional complexity and cost, Phase 5 was discontinued and the project was wrapped up at Phase 4. All Phase 5 resources (S3 bucket, Knowledge Base) were manually deleted before the final `terraform destroy`.

---

## Screenshots

### Phase 0 — Environment Restore
![Project D Restore Slack Notification](./images/project-d-restore-slack-notification-20261108.png)

### Phase 2 — DynamoDB Chat History
![DynamoDB Chat History](./images/phase2-dynamodb-chat-history.png)

### Phase 3 — Bedrock Guardrails
![Guardrails Config](./images/phase3-guardrails-config.png)

### Phase 4 — Observability
![API Response](./images/phase4-api-response.png)
![CloudWatch Custom Metrics](./images/phase4-cloudwatch-metrics.png)
![Slack Alerts](./images/phase4-slack-alerts.png)
![X-Ray Traces](./images/phase4-xray-traces.png)

### Phase 5 (Scoped Out) — RAG Attempt
![RAG Sync Complete](./images/phase5-rag-sync-complete.png)
![RAG Slack Alert Recovered](./images/phase5-rag-slack-alert-recovered.png)

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/ask` | Send a message to Claude Haiku 4.5; returns AI reply + chat history |
| GET | `/items` | List all items (CRUD — inherited from Project D) |
| POST | `/items` | Create a new item |
| GET | `/items/{id}` | Get a single item |
| PUT | `/items/{id}` | Update an item |
| DELETE | `/items/{id}` | Delete an item |

### `/ask` Request / Response

```json
// Request
{ "message": "Tell me about serverless architecture." }

// Response
{
  "reply": "Serverless architecture allows you to build ...",
  "session_id": "uuid-v4",
  "history_count": 3,
  "replied_at": "2026-11-26T20:45:12+09:00"
}
```

---

## Infrastructure (Terraform)

| File | Description |
|------|-------------|
| `main.tf` | Provider configuration (AWS ap-northeast-1) |
| `variables.tf` | Input variables (region, project name, alarm email) |
| `outputs.tf` | Outputs (API endpoint, Lambda ARN, table names) |
| `lambda.tf` | Lambda function; env vars for Bedrock model, Guardrail IDs, table names |
| `iam.tf` | IAM roles — Lambda execution (Bedrock, DynamoDB, CloudWatch, Guardrails) |
| `dynamodb.tf` | `items` table + `chat_history` table (TTL enabled) |
| `apigateway.tf` | REST API, methods, proxy integration, stage with access logging |
| `cloudwatch.tf` | Log groups, custom metric filters, alarms, SNS topic |
| `guardrails.tf` | Bedrock Guardrail resource (content filtering policies) |
| `codebuild.tf` | CodeBuild project for CI pipeline |
| `codedeploy.tf` | CodeDeploy application for deployment automation |

---

## Key Learnings & Pitfalls

| # | Learning | Detail |
|---|----------|--------|
| 1 | Lambda `$LATEST` alias wiring | CodeDeploy requires a versioned alias, not `$LATEST`; wiring `$LATEST` causes deploy failures silently |
| 2 | Bedrock model ID format for Tokyo region | Must use `jp.anthropic.claude-*` prefix for ap-northeast-1; the global `anthropic.claude-*` ID returns `ValidationException` |
| 3 | Guardrail version must be `"DRAFT"` before publish | Passing an integer version before `create_guardrail_version` is called causes a 400 error; use `DRAFT` during development |
| 4 | CloudWatch custom metrics require explicit `put_metric_data` | Bedrock does not emit latency/token metrics automatically; Lambda must call `cloudwatch.put_metric_data()` after each Bedrock invocation |
| 5 | Bedrock Managed Knowledge Base API restrictions (Phase 5 attempt) | `retrieve()` and `retrieve_and_generate()` are not supported for MANAGED-type Knowledge Bases; only `AgenticRetrieveStream` works, which is a streaming API requiring a different Lambda architecture. Phase 5 was scoped out as a result |
| 6 | PowerShell UTF-8 encoding for Japanese input | Japanese characters in `curl` payloads get garbled (`???`) under default PowerShell encoding; use `[System.IO.File]::WriteAllText()` with explicit UTF-8 encoding and file-based payloads |
| 7 | DynamoDB TTL for chat history | Setting `ttl` attribute as a Unix timestamp + `TimeToLiveSpecification` in Terraform enables automatic expiry without Lambda-side cleanup logic |

---

## Reproducibility

The full stack (Lambda, API Gateway, DynamoDB × 2, CloudWatch, IAM, Guardrails) is
managed by Terraform. Verified by `terraform destroy` → `terraform apply` with no
manual steps required.

---

## Cost

Total AWS spend across all Project F phases (November – December 2026): **~$1.26**

| Service | Notes |
|---------|-------|
| Lambda | Negligible (within free tier) |
| API Gateway | Negligible |
| DynamoDB | On-demand; near-zero at dev traffic |
| Bedrock | Per-token billing; Claude Haiku 4.5 is cost-efficient |
| CloudWatch | Log storage + custom metrics; minimal |
| Bedrock Guardrails | Per-invocation; minimal at dev scale |
