# OpsBrain AI — Autonomous Enterprise Support & Operations Copilot

> **Project Goal:** Build an industry-grade, multi-tenant, sellable AI-native B2B SaaS application from scratch while mastering the modern Agentic AI engineering stack.

---

## What We Are Building

**OpsBrain AI** is a B2B SaaS platform that companies connect to their internal knowledge base (SOPs, runbooks, product docs, policies) and operational tools (databases, issue trackers, CRMs, Slack/email) so autonomous AI agents can:

1. **Answer & Cite Accurately (Production RAG):** Resolve customer and internal employee questions using tenant-isolated hybrid search, reranking, and strict source citations.
2. **Execute Multi-Step Workflows Safely (LangGraph + HITL):** Triage issues, check live databases, draft actions (refunds, ticket escalations, order updates), pause for **Human-in-the-Loop (HITL)** approval on high-risk actions, and resume seamlessly from persistent state.
3. **Plug Into Any Company Stack (MCP):** Expose internal tools and let enterprise customers connect external tools via standardized **Model Context Protocol (MCP)** servers.
4. **Collaborate Across Specialized Agents (A2A):** Delegate work between independent agents (*Research Agent*, *Ops Action Agent*, *Compliance/QA Agent*) using Google's **Agent-to-Agent (A2A)** protocol.
5. **Monitor Cost, Quality & Compliance (Langfuse + Guardrails):** Trace every LLM call, tool invocation, and agent hop; meter token/dollar usage per tenant for SaaS billing; enforce PII/prompt-injection guardrails; run automated evals.

---

## Why This Project Is Both Industry-Grade & Sellable

- **Real B2B Value:** Replaces brittle rule-based chatbots and manual L1/L2 support/ops triage.
- **Built for Multi-Tenancy:** Every table, vector index, Redis key, MCP scope, and Langfuse trace is isolated by `org_id`.
- **Production Architecture:** Async FastAPI, Postgres + pgvector, Redis + background workers, SSE streaming, Docker Compose, GitHub Actions CI/CD, and cloud deployment.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **API & Backend** | FastAPI, Pydantic v2, SQLAlchemy 2.0 (async), Alembic, PostgreSQL, Redis, ARQ/Celery |
| **LLM & Extraction** | LangChain (LCEL, structured outputs, model router, document loaders) |
| **Retrieval (RAG)** | pgvector / Qdrant, Hybrid Search (Dense + BM25), Cross-Encoder Reranking, RAGAS |
| **Agent Orchestration** | LangGraph (StateGraph, Postgres Checkpointer, CRAG, Human-in-the-Loop interrupts) |
| **Tool Protocol** | MCP (Model Context Protocol — custom servers + client runtime) |
| **Multi-Agent Protocol** | A2A (Agent Cards, task lifecycle, cross-service delegation) |
| **Observability & Evals** | Langfuse (tracing, prompt management, per-tenant cost tracking, evals) |
| **Safety & Security** | JWT + API Keys, RBAC, Rate Limiting, PII redaction, Prompt-injection guardrails |
| **Frontend & Billing** | Next.js (Copilot Inbox, Knowledge Manager, Approval Queue, Usage Dashboard), Stripe-ready metering |
| **Infra & DevOps** | Docker, Docker Compose, pytest, ruff, mypy, GitHub Actions |

---

## Target Monorepo Structure (Will Grow Phase by Phase)

```text
opsbrain-ai/
├── README.md
├── ROADMAP.md
├── CONVERSATION_LOG.md
├── docker-compose.yml
├── .env.example
├── apps/
│   ├── api/                 # FastAPI multi-tenant gateway & SSE streaming
│   ├── worker/              # Async ingestion, evals & background jobs
│   ├── agents/              # LangGraph orchestrator + A2A specialized agents
│   ├── mcp-servers/         # Custom MCP servers (Ops DB, Ticketing, Docs)
│   └── web/                 # Next.js SaaS dashboard & embeddable widget
├── packages/
│   └── shared/              # Shared schemas, config, logging, guardrails
├── tests/
│   ├── unit/
│   ├── integration/
│   └── evals/               # Golden datasets & LLM-as-a-judge regression suite
└── .github/workflows/       # CI/CD pipelines
```
