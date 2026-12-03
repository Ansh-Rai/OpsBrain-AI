c# AgenticFoundry — Learn & Build Engineering Roadmap

**Workflow:**
1. Watch & practice a topic/playlist (starting with **FastAPI**).
2. Tell me: *"I completed `<topic>`"*.
3. We design that phase's architecture together (like a real systems engineering team), build it cleanly in this workspace, write tests + verification scripts, and prove it works end-to-end before moving on.

---

## Phase 0: Engineering Foundation & Workspace Setup
- [x] Define flagship platform (**AgenticFoundry — Multi-Tenant Agent Operating System & Studio**)
- [x] Create project workspace & preserve roadmap/session logs
- [x] Initialize Git repo & connect GitHub remote (`https://github.com/Ansh-Rai/OpsBrain-AI` — can rename to `AgenticFoundry` anytime)
- [ ] Python tooling (`uv` / `pyproject.toml`), `ruff`, `mypy`, `pytest`, `.env.example` (alongside Phase 1 kickoff)

---

## Phase 1: Multi-Tenant Platform Core, RBAC & Async Run Engine (After Your FastAPI Playlist)
**Concepts Applied:** Async Python, FastAPI Lifespan & DI, Pydantic v2, Postgres + Alembic, Redis Streams, 5-Tier RBAC, SSE Streaming.
- [ ] FastAPI app factory (`/api/v1/...`), structured JSON logging, correlation IDs, global exception handlers, `/health` & `/ready`
- [ ] PostgreSQL + async SQLAlchemy 2.0 + Alembic migrations
- [ ] Multi-tenant Foundry domain model (`organizations`, `users`, `api_keys`, `agents`, `agent_versions`, `tools`, `knowledge_bases`, `agent_runs`, `run_steps`, `eval_datasets`, `usage_events`)
- [ ] JWT auth + scoped AaaS client API keys + 5-tier RBAC (`super_admin`, `admin`, `developer`, `operator`, `auditor`) with strict `org_id` tenant enforcement
- [ ] Async agent execution & batch inference endpoints pushing jobs into **Redis Streams** + sliding-window rate limiting + ARQ/Celery worker
- [ ] Multiplexed **Server-Sent Events (SSE)** stream for live agent execution steps, tool calls & token telemetry
- [ ] Docker Compose (`api`, `worker`, `postgres`, `redis`) + `pytest` integration tests

---

## Phase 2: Multi-LLM Gateway, Model Router & Document Ingestion (After Your LangChain Playlist)
**Concepts Applied:** LCEL, Multi-LLM Routing, Structured Outputs, Retries/Fallbacks, FinOps Token Metering.
- [ ] Provider-agnostic **Multi-LLM Gateway** (tiered routing: fast/cheap models for triage & sub-tasks; frontier models for planning & critique)
- [ ] Automatic fallback chain + exponential backoff retries + per-tenant token/USD usage & budget capture
- [ ] Pydantic-enforced structured outputs for:
  - **Agent Blueprint & Config Compiler** (validates template type, system prompt, tool bindings, safety bounds)
  - **Intent & Complexity Classifier** (routes incoming queries to the cheapest effective model tier)
- [ ] Async multi-format knowledge ingestion pipeline (PDF, Markdown, CSV, JSON) with chunking, metadata tagging, and versioned re-indexing per tenant

---

## Phase 3: Dual Memory (Semantic RAG + Episodic Memory) (After Your RAG Study)
**Concepts Applied:** Dense + Sparse Hybrid Search, Reranking, Episodic Memory, Provenance Citations, RAG Evals.
- [ ] **Semantic Knowledge Engine:** `pgvector` dense search + BM25 sparse search -> **Hybrid Search** with Reciprocal Rank Fusion (RRF), strictly isolated by `org_id` & `knowledge_base_id`
- [ ] Cross-encoder reranker (BGE / Cohere) + inline provenance (`[kb_id:doc_id:chunk_id]`)
- [ ] **Episodic Memory Store:** Automatically summarizes and indexes past agent runs, user preferences, and human corrections so agents recall relevant historical experience across sessions
- [ ] **Knowledge Sharing & Scoping:** Share read-only global/org knowledge bases across selected agents with role-based permissions
- [ ] Automated RAG evaluation suite (Faithfulness, Answer Relevance, Context Recall)

---

## Phase 4: Multi-Pattern Agent Template Engine & Time-Travel (After Your LangGraph Playlist)
**Concepts Applied:** StateGraphs, Reusable Design Patterns, Cyclic Critique Loops, Persistent Checkpointing, HITL, Time-Travel.
- [ ] Build the **Agent Pattern Template Engine** supporting 5 selectable architectures out-of-the-box:
  - **ReAct** (Reason + Act loop)
  - **ReAct-Critic** (adds self-critique & refinement before answering)
  - **Planner-Executor** (upfront task decomposition + step execution)
  - **Planner-Executor-Critic** (plan verification + failure replanning loop)
  - **Meta / Supervisor** (orchestrates multiple sub-agents dynamically)
- [ ] Persistent `PostgresSaver` checkpointer storing state snapshots at every node for crash recovery & auditability
- [ ] **Human-in-the-Loop (HITL) Approval Gates:** Pause before high-risk tool executions; expose `/runs/{id}/approve` or `/runs/{id}/edit`
- [ ] **Time-Travel Fork & Replay API:** Rewind any completed or failed run to node checkpoint `k`, modify state/inputs/template settings, fork a new execution timeline, and diff trajectories side-by-side

---

## Phase 5: Sandboxed Tool & MCP Hub + Shadow-Mode Dry Runs (After Your MCP Study)
**Concepts Applied:** Model Context Protocol, Tool Versioning & Rollback, Isolated Sandboxing, Shadow-Mode Simulation.
- [ ] **Tool Registry & Versioning:** Register custom Python tools with strict Pydantic input/output schemas, semantic versions (`v1`, `v2`), rollback support, and soft-delete conflict checks
- [ ] **Sandboxed Code Execution Runner:** Execute custom tool code inside an isolated environment stripped of core platform secrets/env vars with CPU/memory/timeout limits
- [ ] **Dynamic MCP Client Runtime + Built-In MCP Connectors:** Connect external **MCP servers** per tenant with short-lived, capability-scoped credentials
- [ ] **Shadow-Mode Dry-Run Engine:** Run agents against a simulated "dry-run" MCP layer that records exact proposed API/database mutations and diffs without touching live client production systems

---

## Phase 6: Native A2A Agent Federation (After Your A2A Study)
**Concepts Applied:** Agent-to-Agent Protocol, Agent Cards, Cross-Agent Discovery, Distributed Task Lifecycles.
- [ ] Automatic **A2A Server Adapter:** Every deployed Foundry agent publishes a standard `/.well-known/agent.json` Agent Card describing its skills, auth, and schemas
- [ ] **A2A Task Orchestrator:** Handles async A2A task lifecycles (`submitted`, `working`, `input-required`, `completed`, `failed`)
- [ ] **Cross-Agent Collaboration:** Allow a Foundry `Supervisor` agent to delegate sub-tasks to external A2A agents or specialized peer Foundry agents (e.g., *Research Agent ↔ Financial Analyst Agent ↔ Critic Agent*)

---

## Phase 7: Observability, Ground-Truth Eval Studio & Guardrails (After Your Langfuse Study)
**Concepts Applied:** Distributed Tracing, Ground-Truth Testing, LLM-as-a-Judge, Guardrails, FinOps Circuit-Breakers.
- [ ] End-to-end **Langfuse** tracing linking `API/AaaS request -> LLM Router -> Dual Memory -> LangGraph template nodes -> MCP Sandbox -> A2A calls`
- [ ] **Ground-Truth Eval & Promotion Gate:** Upload golden input/expected-output test suites; compare `agent_v1` vs `agent_v2` (accuracy, latency, cost, tool-call correctness) before promoting to live client traffic
- [ ] **Guardrails & FinOps Circuit-Breakers:** PII redaction before external LLM calls, prompt-injection detection, runaway loop limits, and hard per-tenant daily/monthly USD caps
- [ ] **Correction-to-Eval Flywheel:** Automatically convert human HITL edits/rejections into new ground-truth regression test cases

---

## Phase 8: AgenticFoundry Studio UI, AaaS Client Portal & Deployment (Ship It!)
**Concepts Applied:** Visual Agent Studio, Real-Time Trace Visualization, Client White-Labeling, CI/CD, Cloud Hosting.
- [ ] **Next.js AgenticFoundry Studio & Client Portal:**
  - **Agent Builder & Template Picker:** Configure prompts, pick `ReAct` / `Planner-Executor-Critic` / `Supervisor`, bind Knowledge Bases & MCP tools
  - **Live Graph Playground & Time-Travel Diff Viewer:** Watch nodes fire in real time, inspect memory retrieval, rewind & fork failed runs
  - **Tool & MCP Hub UI:** Test tools in Shadow-Mode, manage versions & rollbacks
  - **Eval & FinOps Analytics:** Side-by-side model/version benchmarks, cost per tenant, trace drilldowns
  - **1-Click Deploy as AaaS:** Generate client API keys, embeddable chat widget snippet, and A2A Agent Card URL
- [ ] GitHub Actions CI/CD (`ruff`, `mypy`, `pytest`, automated eval regression gate, Docker builds)
- [ ] Production cloud deployment (API + Worker + Agent Runtime + Postgres/pgvector + Redis + Langfuse + Web)
