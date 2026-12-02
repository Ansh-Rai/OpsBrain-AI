# OpsBrain AI — Learn & Build Engineering Roadmap

**Workflow:**
1. You watch & practice a topic/playlist (e.g., FastAPI).
2. Tell me: *"I completed `<topic>`"*.
3. We design that phase's architecture together (like a real engineering team), build it cleanly inside `/Users/anshrai/Desktop/opsbrain-ai`, write tests, and verify it works end-to-end before moving on.

---

## Phase 0: Engineering Foundation & Workspace Setup
- [x] Define flagship sellable AI-native product (**OpsBrain AI**)
- [x] Create project workspace on Desktop & preserve roadmap/session logs
- [x] Initialize Git repo & connect GitHub remote (`https://github.com/Ansh-Rai/OpsBrain-AI`)
- [ ] Python tooling (`uv` / `pyproject.toml`), `ruff`, `mypy`, `pytest`, `.env.example` (alongside Phase 1 kickoff)

---

## Phase 1: Production Backend Foundation (After Your FastAPI Playlist)
**Concepts Applied:** Async Python, REST design, Pydantic v2, Dependency Injection, Auth, DB Migrations, Rate Limiting, Streaming.
- [ ] FastAPI app factory with versioned routes (`/api/v1/...`), lifespan management, structured JSON logging, and global exception handlers
- [ ] PostgreSQL + async SQLAlchemy 2.0 + Alembic migrations
- [ ] Multi-tenant data model: `organizations`, `users`, `api_keys`, `threads`, `messages`, `documents`, `usage_events`
- [ ] JWT auth + scoped API keys + Role-Based Access Control (`owner`, `admin`, `member`)
- [ ] Redis setup for sliding-window rate limiting + ARQ/Celery background task queue
- [ ] Server-Sent Events (SSE) streaming endpoint scaffold + `/health` & `/ready` probes
- [ ] Docker Compose (`api`, `postgres`, `redis`) + `pytest` integration tests

---

## Phase 2: LLM Gateway & Structured Extraction (After Your LangChain Playlist)
**Concepts Applied:** LCEL, Provider Abstraction, Structured Outputs, Retries/Fallbacks, Document Loaders.
- [ ] Model-agnostic LLM Service (swap OpenAI / Anthropic / Gemini / Ollama via config)
- [ ] Automatic fallback chain + exponential backoff retries + token usage capture
- [ ] Pydantic-enforced structured outputs for:
  - Ticket/Query classification (`intent`, `urgency`, `sentiment`, `needs_human`)
  - Entity extraction (`customer_id`, `order_id`, `product_area`)
- [ ] Document parsing & chunking pipeline (PDF, Markdown, HTML, CSV) triggered asynchronously via background worker

---

## Phase 3: Production-Grade Tenant-Isolated RAG (After Your RAG Study)
**Concepts Applied:** Embeddings, Vector Search, Hybrid Search, Reranking, Grounding, RAG Evaluation.
- [ ] `pgvector` (or Qdrant) + BM25 sparse search -> **Hybrid Search** with Reciprocal Rank Fusion (RRF)
- [ ] Strict tenant & permission metadata filtering (`org_id`, `visibility`, `doc_type`) so Tenant A never leaks into Tenant B
- [ ] Cross-encoder reranker (e.g., Cohere / BGE reranker) to boost top-k precision
- [ ] Inline citation grounding (`[doc_id:chunk_id]`) + "I don't know / escalate" abstention threshold
- [ ] Automated RAG evaluation suite (Faithfulness, Context Recall, Answer Relevance via RAGAS / LLM-as-judge)

---

## Phase 4: Stateful Agentic Workflows & HITL (After Your LangGraph Playlist)
**Concepts Applied:** StateGraphs, Conditional Edges, Cyclic Self-Correction, Memory Checkpointing, Human-in-the-Loop.
- [ ] Persistent `PostgresSaver` checkpointer for multi-turn conversation memory & crash recovery
- [ ] **Self-Correcting RAG (CRAG):** Grade retrieved docs -> rewrite query or ask clarifying question if low relevance
- [ ] **Supervisor / Planner-Executor Graph:** Triage -> Research -> Draft Action -> Verify
- [ ] **Human-in-the-Loop (HITL) Interrupts:** Pause graph execution before sensitive tool actions (refunds, DB writes, external emails); expose `/approvals/{thread_id}` approve/reject/edit endpoints to resume the graph
- [ ] Streaming graph node updates (`thinking`, `searching`, `awaiting_approval`, `token`) over SSE

---

## Phase 5: Standardized Tool Ecosystem (After Your MCP Study)
**Concepts Applied:** Model Context Protocol (Tools, Resources, Prompts, Transports, Auth Scopes).
- [ ] Build custom **MCP Server #1 (Ops Postgres/CRM Server):** Read customer/order records, update ticket status (read vs. write permission tiers)
- [ ] Build custom **MCP Server #2 (Engineering/Ticketing Server):** Search & create issues (e.g., GitHub/Linear mock or live integration)
- [ ] Build **MCP Client Runtime** inside our LangGraph agent to dynamically discover & invoke MCP tools
- [ ] Per-tenant MCP configuration & credential isolation (customers can connect their own MCP servers)

---

## Phase 6: Multi-Agent Architecture Across Services (After Your A2A Study)
**Concepts Applied:** Agent-to-Agent Protocol, Agent Cards, Task Delegation, Async Multi-Agent Coordination.
- [ ] Refactor specialized agents into A2A-compliant services publishing `/.well-known/agent.json` Agent Cards:
  - **Knowledge Research Agent** (deep RAG & synthesis)
  - **Ops Action Agent** (MCP execution + HITL gating)
  - **Compliance & QA Auditor Agent** (verifies policy adherence, tone, SLA, and no leaked PII)
- [ ] Orchestrator delegates subtasks over A2A with task state tracking (`submitted`, `working`, `input-required`, `completed`, `failed`)

---

## Phase 7: Observability, Guardrails & SaaS Metering (After Your Langfuse Study)
**Concepts Applied:** Distributed Tracing, FinOps/Cost Metering, Prompt Management, Guardrails, Evals.
- [ ] Langfuse integration tracing every FastAPI request -> LangGraph node -> LLM call -> MCP tool -> A2A hop
- [ ] **Per-Tenant Cost & Token Metering:** Log exact input/output tokens and USD cost per `org_id` to power SaaS billing tiers & hard/soft budget caps
- [ ] Versioned prompts managed in Langfuse (A/B test prompts without redeploying code)
- [ ] Guardrails layer: PII masking/redaction, prompt-injection detection, output policy checks
- [ ] Online & CI/CD evaluation pipelines (golden dataset regression tests on every PR)

---

## Phase 8: Frontend, Billing & Cloud Deployment (Ship It!)
**Concepts Applied:** Full-Stack Integration, CI/CD, Containerization, Cloud Hosting, SaaS Monetization.
- [ ] Next.js Dashboard:
  - AI Copilot Chat + Live Agent Step/Citation Viewer
  - Human-in-the-Loop Approval Queue
  - Knowledge Base Upload & Indexing Status
  - Per-Tenant Usage, Cost & Trace Analytics
- [ ] Embeddable JS Chat Widget (so customers can drop OpsBrain onto their own site)
- [ ] Stripe-ready usage metering hooks (Free / Pro / Enterprise quotas)
- [ ] GitHub Actions CI/CD (`ruff`, `mypy`, `pytest`, Docker build)
- [ ] Production deployment (Cloud API + Worker + Managed Postgres/pgvector + Redis + Langfuse + Web)
