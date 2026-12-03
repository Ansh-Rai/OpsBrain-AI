# AgenticFoundry — Multi-Tenant Agent Operating System & Studio

> **Project Goal:** Build a lean, production-grade, sellable **AI Agent Operating System ("Agent-as-a-Service" Studio)** from scratch while mastering the full modern Agentic AI engineering stack. Inspired by enterprise platforms like *Infosys Agentic Foundry*, re-engineered without heavy legacy bloat and upgraded with **LangGraph Time-Travel debugging, Shadow-Mode MCP sandboxing, and native A2A federation**.

---

## Why AgenticFoundry?

Most tutorials build a single hardcoded chatbot. **AgenticFoundry** is the **factory and runtime platform** that lets you design, test, govern, and deploy *any* production AI agent—solving two goals at once:

1. **Learn Every Agentic Pattern Deeply:** Instead of guessing how patterns work, you build an engine that runs **ReAct**, **ReAct-Critic**, **Planner-Executor**, **Planner-Executor-Critic**, and **Supervisor/Meta** templates side-by-side—along with dual memory, MCP sandboxing, A2A agent networks, and ground-truth evals.
2. **Sell Real Value to Clients ("Agency-in-a-Box" / Agent-as-a-Service):** Instead of rebuilding boilerplate for every client, spin up an isolated tenant (`org_id`), upload their documents, connect their business tools via MCP, prove accuracy with automated Ground-Truth Evals, and deliver a live API + embeddable widget with token/cost tracking.

---

## Core Platform Capabilities

1. **Multi-Pattern Agent Template Engine (`LangGraph`):**
   - Selectable architectural templates: **ReAct**, **ReAct-Critic**, **Planner-Executor**, **Planner-Executor-Critic**, and **Meta / Supervisor**.
   - Persistent `PostgresSaver` checkpointing, **Human-in-the-Loop (HITL)** approval gates before risky actions, and **Time-Travel Replay** (rewind any run to step $k$, tweak state/prompt, fork a new run, and diff outcomes).
2. **Multi-LLM Gateway & FinOps Router (`LangChain`):**
   - Provider-agnostic routing (cheap/fast models for classification & routing; frontier models for complex planning/critique), automatic retries & fallbacks, Pydantic structured outputs, and strict per-tenant token/USD metering.
3. **Dual Memory & Hybrid Knowledge Engine (`RAG`):**
   - **Semantic Knowledge Base:** `pgvector` + BM25 Hybrid Search (RRF) + Cross-Encoder Reranking with inline document provenance and strict `org_id` tenant isolation.
   - **Episodic Memory:** Captures past task trajectories, tool outcomes, and human corrections so agents improve across sessions.
4. **Versioned Tool & MCP Hub + Shadow-Mode Sandbox (`MCP`):**
   - Register custom Python tools (with version history, rollback safeguards, and isolated sandbox execution) and connect external **Model Context Protocol (MCP)** servers.
   - **Shadow-Mode Dry Runs:** Test tool calls in a simulated sandbox (inspecting exact payload & state diffs) before unlocking production credentials for a client.
5. **Native Agent-to-Agent Federation (`A2A`):**
   - Any agent built in AgenticFoundry can publish an **Agent Card** (`/.well-known/agent.json`), allowing specialized agents to discover, delegate, and verify work over Google's **A2A** protocol.
6. **Governance, Ground-Truth Evals & AaaS Delivery (`Langfuse` + RBAC):**
   - 5-tier **RBAC** (`super_admin`, `admin`, `developer`, `operator`, `auditor`), PII & prompt-injection guardrails, per-tenant FinOps budget circuit-breakers, automated Ground-Truth + LLM-as-a-judge regression gates, and 1-click **Agent-as-a-Service (AaaS)** API/widget deployment.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **API & Async Runtime** | FastAPI, Pydantic v2, SQLAlchemy 2.0 (async), Alembic, PostgreSQL, Redis Streams, ARQ/Celery, SSE |
| **Multi-LLM Gateway** | LangChain (LCEL, tiered model router, structured outputs, fallback chains, token/cost metering) |
| **Memory & Knowledge (RAG)** | `pgvector`, BM25 Hybrid Search (RRF), Episodic Memory Store, Cross-Encoder Reranking, RAGAS |
| **Agent Pattern Engine** | LangGraph (StateGraph templates, `PostgresSaver`, HITL interrupts, Time-Travel fork/replay) |
| **Tool & Sandbox Hub** | MCP (Tool registry, versioning & rollback, sandboxed code execution, Shadow-Mode dry runs) |
| **Multi-Agent Interop** | A2A (Agent Cards `/.well-known/agent.json`, async task lifecycle, cross-agent delegation) |
| **Observability, Evals & Safety** | Langfuse (distributed tracing, FinOps circuit-breakers), Ground-Truth Eval Harness, PII/Injection Guardrails |
| **Studio UI & Client Portal** | Next.js (Agent Template Builder, Live Graph & Time-Travel Diff Viewer, Eval Studio, AaaS Client Portal) |
| **Infra & DevOps** | Docker, Docker Compose, `uv`, `pytest`, `ruff`, `mypy`, GitHub Actions CI/CD |

---

## Target Monorepo Structure (Grows Phase by Phase)

```text
agenticfoundry/ (workspace: opsbrain-ai)
├── README.md
├── ROADMAP.md
├── CONVERSATION_LOG.md
├── docker-compose.yml
├── .env.example
├── apps/
│   ├── api/                 # FastAPI multi-tenant gateway, RBAC, AaaS endpoints & SSE streaming
│   ├── worker/              # Async Redis Streams/ARQ workers: ingestion, batch runs & eval jobs
│   ├── agents/              # LangGraph agent pattern templates + A2A federation services
│   ├── mcp-hub/             # Tool registry, sandboxed code runner, Shadow-Mode & MCP connectors
│   └── web/                 # Next.js AgenticFoundry Studio, Eval Dashboard & Client AaaS Portal
├── packages/
│   └── shared/              # Shared schemas, tenant context, guardrails, metering & receipts
├── tests/
│   ├── unit/
│   ├── integration/
│   └── evals/               # Ground-truth datasets & LLM-as-a-judge regression suite
└── .github/workflows/       # CI/CD pipelines
```
