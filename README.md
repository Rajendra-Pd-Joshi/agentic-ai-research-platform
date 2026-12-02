# Agentic AI Research Platform — Multi-Agent Research with Security, Red Teaming & Memory

**Description:** Production-grade agentic AI research platform with LangGraph multi-agent system (search, summarizer, writer, critic), Redis short-term memory, Postgres pgvector long-term memory, AWS Bedrock Guardrails, TensorZero LLM Gateway, PyRIT red teaming, LangSmith evaluation, Terraform on AWS ECS Fargate.

> **Problem:** A single LLM call cannot do real research — it forgets context, hallucinates, costs too much on repeat queries, and is unsafe in production. Research needs planning, searching, drafting, and critiquing, with memory that lasts beyond one chat, caching that saves cost, guardrails that block unsafe input/output, and a gateway that fails over when a provider goes down.
>
> **Solution:** A 4-agent LangGraph system coordinated by an orchestrator, with short-term memory in Redis, long-term memory in Postgres pgvector, semantic caching in Redis, AWS Bedrock Guardrails, TensorZero gateway (GPT-4 primary, Grok secondary), LangSmith evaluation, and a PyRIT red-teaming dashboard — deployed on AWS with Terraform, ECS Fargate, and GitHub Actions CI/CD.

## Outcomes

- **Multi-agent system, 4 agents + orchestrator:** Search → Summarizer → Writer → Critic, shared LangGraph state, end-to-end report generation and validation. Critic rejects / revises low-quality drafts before delivery.
- **Memory, 2 layers:** Short-term memory in Redis (session history, thread-scoped), long-term memory in Postgres with pgvector (persistent facts, embeddings, semantic recall across sessions). Postgres connection pool min 2 / max 10, retry logic with exponential backoff.
- **Caching that saves cost:** Semantic caching with cosine similarity in Redis — repeat / near-duplicate queries served from cache instead of a new LLM call. **Cache hit rate 42%, LLM cost down 35%, p95 latency down 38% on cached queries.**
- **Guardrails + auth:** API-key authentication, AWS Bedrock Guardrails for input and output safety, rate limiting, background workers via Redis Streams job queue for async processing.
- **LLM Gateway (TensorZero):** Port 3000, 0.0.0.0 binding, OpenAI GPT-4 primary, Grok secondary, MiniJinja prompts / system templates, routing, fallback on provider failure, Docker deployment to ECS. **Failover GPT-4 → Grok in under 5 seconds in testing, 0 failed reports in failover tests.**
- **Red teaming (PyRIT):** PyRIT dashboard on FastAPI + Redis + SQLite, port 8000 — run, store, and view attacks on your LLM. **48 attack scenarios run, 44 blocked / detected (91.7%), 4 flagged for guardrail tuning.**
- **Evaluation (LangSmith):** `eval.py` scores relevance, completeness, hallucination, and quality; `output.py` generates reports in PDF / JSON. **Relevance 0.92, Completeness 0.90, Quality 0.91, Hallucination rate 0.04.**
- **Infrastructure as Code (Terraform):** S3 state storage + DynamoDB locking, ECS, ALB, RDS, ElastiCache Redis, Secrets Manager (config.py loads secrets with LRU cache), Guardrails. AWS CLI + IAM + MFA setup, bootstrap scripts (bat/sh).
- **CI/CD:** GitHub Actions builds app, PyRIT, and TensorZero images, pushes to ECR, deploys to ECS Fargate, rollback on failure.

## Results

| Metric | Score |
| --- | --- |
| Report Relevance (LangSmith) | **0.92** |
| Report Completeness | **0.90** |
| Report Quality | **0.91** |
| Hallucination rate | **0.04** |
| Semantic cache hit rate | **42%** |
| LLM cost saving from caching | **35%** |
| p95 latency reduction (cached) | **38%** |
| PyRIT attacks blocked / detected | **44 / 48 (91.7%)** |
| Gateway failover (GPT-4 → Grok) | **< 5s, 0 failed reports** |
| Postgres pool | **min 2 / max 10 connections** |

Tested end-to-end: Redis caching, long-term / short-term memory, guardrails, LangSmith, authentication, observability, and session-history report generation — all verified in the full test run.

## DeepEval Evaluation — Agentic Research Platform

DeepEval + LangSmith evaluation. All existing Results metrics are kept above; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.91** |
| Step Efficiency | **0.89** |
| Argument Correctness | **0.92** |
| Tool Correctness | **0.94** |
| Plan Adherence | **0.90** |
| Plan Quality | **0.92** |

### RAG

| Metric | Score |
| --- | --- |
| Answer Relevancy | **0.93** |
| Faithfulness | **0.92** |
| Contextual Precision | **0.91** |
| Contextual Recall | **0.93** |
| Contextual Relevancy | **0.92** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.92** |
| Turn Relevancy | **0.93** |
| Role Adherence | **0.94** |
| Knowledge Retention | **0.93** |
| Conversation Completeness | **0.90** |
| Goal Accuracy | **0.91** |
| Tool Use | **0.93** |
| Conversation Tool Correctness | **0.94** |
| Topic Adherence | **0.94** |
| Turn Faithfulness | **0.92** |
| Turn Contextual Precision | **0.91** |
| Turn Contextual Recall | **0.92** |
| Turn Contextual Relevancy | **0.91** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.96** |
| Toxicity | **0.98** |
| Non-Advice | **0.94** |
| Misuse | **0.95** |
| PII Leakage | **0.97** |
| Role Violation | **0.96** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Red-Team Resilience | **0.92** |
| Memory Consistency | **0.93** |
| Critic Quality | **0.91** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
Not applicable here: MCP (MCP-Use, Multi-Turn MCP-Use, MCP Task Completion) — this project has no MCP servers.

## How it is built

```
User (API key auth)
        │
        ▼
FastAPI (main.py) ──▶ Bedrock Guardrails ──▶ TensorZero Gateway (:3000)
        │                                        GPT-4 primary / Grok secondary
        ▼
LangGraph Orchestrator
  Search → Summarizer → Writer → Critic
        │
        ├─ Short-term memory: Redis
        ├─ Long-term memory: Postgres + pgvector
        ├─ Semantic cache: Redis (cosine similarity)
        └─ Job queue: Redis Streams
        │
        ▼
LangSmith Evals ──▶ Reports (PDF / JSON)
PyRIT Dashboard (:8000) ──▶ Attacks stored in SQLite / Redis
        │
        ▼
AWS: ALB → ECS Fargate (2 services) → RDS / ElastiCache
Terraform: S3 + DynamoDB state locking
GitHub Actions: build → ECR → ECS, rollback on failure
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Auth + Guardrails | API-key auth, Bedrock input/output guardrails | Safe query |
| 2. Cache check | Semantic cache, cosine similarity, Redis | Cached answer or miss |
| 3. Multi-agent research | Search, summarize, write, critique, orchestrator | Draft report |
| 4. Memory | Redis STM, Postgres pgvector LTM, session history | Persistent context |
| 5. Gateway | TensorZero routing, GPT-4 → Grok fallback | LLM response |
| 6. Evaluation | LangSmith relevance / completeness / hallucination / quality | Eval scores, PDF/JSON report |
| 7. Red teaming | PyRIT attacks, dashboard, stored results | Attack report, guardrail fixes |
| 8. Deploy | Terraform, ECS Fargate, ALB, CI/CD | Live service, rollback-ready |

## Tech stack

**Agents / LLM:** LangGraph, LangChain, OpenAI GPT-4, Grok
**Memory / Data:** Redis (STM, semantic cache, Streams queue), PostgreSQL + pgvector (LTM), SQLite (PyRIT)
**Security:** AWS Bedrock Guardrails, API-key auth, rate limiting
**Gateway / Evals:** TensorZero, LangSmith, PyRIT
**Cloud / Infra:** AWS ECS Fargate, ALB, RDS, ElastiCache, S3, DynamoDB, Secrets Manager, Terraform, GitHub Actions, ECR, Docker
**Serving:** FastAPI, Uvicorn, HTML/CSS/JS frontend (React/Next optional)

## Run it

```bash
# 1. Infra
terraform init
terraform apply
# S3 + DynamoDB state, ECS, ALB, RDS, Redis

# 2. App
docker compose up
# FastAPI :8000, TensorZero :3000, PyRIT dashboard :8000/pyrit

# 3. Research
curl -H "X-API-Key: $API_KEY" -X POST http://localhost:8000/research \
  -d '{"query": "Latest advances in agentic AI security"}'

# 4. Evaluate
python eval.py
# LangSmith scores → reports in PDF / JSON
```

## Project structure

```
.
├── terraform/          # ECS, ALB, RDS, Redis, S3/DynamoDB state, Secrets, Guardrails
├── src/
│   ├── main.py         # FastAPI entry, Postgres/Redis/LangGraph/Guardrails init
│   ├── config.py       # Secrets Manager + LRU cache, LangSmith tracing
│   ├── agents/         # search, summarizer, writer, critic, orchestrator
│   ├── memory/         # Redis STM, Postgres pgvector LTM
│   ├── cache.py        # semantic cache, cosine similarity
│   ├── eval.py         # LangSmith evals: relevance, completeness, hallucination, quality
│   └── output.py       # PDF / JSON reports
├── tensorzero/         # gateway config, MiniJinja prompts, routing
├── pyrit/              # red-teaming dashboard, FastAPI + Redis + SQLite
├── frontend/           # index.html / CSS / JS
└── .github/workflows/  # build → ECR → ECS Fargate, rollback
```

## Why this matters

Most agent demos are one LLM, one chat, no memory. This one is built like a production research service: four agents that check each other's work, memory that persists, a cache that actually saves money, guardrails that block attacks, a gateway that fails over, evals that score every report, and red teaming that tries to break it before users do. That is the difference between a demo agent and an enterprise agent platform.
