<h1 align="center">Shreyaan Seth</h1>

<p align="center">
  Backend & AI Infrastructure Engineer: agent runtimes, durable workflows, realtime voice AI, PostgreSQL, and AWS.
</p>

<p align="center">
  <a href="https://www.shreyaan.me">Website</a> |
  <a href="https://www.shreyaan.me/case-studies">Case studies</a> |
  <a href="https://linkedin.com/in/shreyaan-seth">LinkedIn</a> |
  <a href="https://github.com/Shreyaan">GitHub</a>
</p>

<p align="center">
  <a href="https://wakatime.com/@7ff87e66-1b59-41b4-bb1d-ec8cec5371c3">
    <img src="https://wakatime.com/badge/user/7ff87e66-1b59-41b4-bb1d-ec8cec5371c3.svg" alt="WakaTime" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Shreyaan&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
</p>

---

I like the part of AI products that has to keep working after the demo: durable execution state, scoped tools, retries, memory, tenant isolation, evals, observability, and deployment paths that survive real users.

Right now I work as an **Engineering Lead, Backend & AI Infrastructure** at **Autonomix Solutions**, where I build and operate backend-heavy AI systems across agents, retrieval, real-time workflows, infrastructure, and product delivery.

## Start Here

**Open source**
- **[OpenRouter AI SDK provider, PR #511](https://github.com/OpenRouterTeam/ai-sdk-provider/pull/511)**: authored and merged the upstream Vercel AI SDK v7 migration to the LanguageModelV4 spec (46 files: model contracts, streaming, tests).
- **[Coolify](https://github.com/coollabsio/coolify)**: contributor to the open-source self-hosting platform.

**Engineering write-ups** (client names removed, numbers real)
- [When an agent boundary stopped paying for itself](https://www.shreyaan.me/case-studies/agent-runtime-architecture): cut one mandatory LLM round-trip, ~35s → ~13s on multi-step queries.
- [Making long-running workflows survive process failure](https://www.shreyaan.me/case-studies/durable-workflow-runtime): persisted waits, approvals, duplicate-safe resume claims on PostgreSQL.
- [Moving tenant isolation from agent prompts into PostgreSQL RLS](https://www.shreyaan.me/case-studies/postgres-rls-agent-isolation): the database, not the model, decides which rows an AI SQL agent sees.
- [Right-sizing an overprovisioned production PostgreSQL workload](https://www.shreyaan.me/case-studies/production-postgres-rightsizing): RDS spend $988 → $320/month, sized from peaks, not averages.

**Product**
- **[Diet Paglu](https://dietpaglu.com)**: AI nutrition tracking for Indian food, with photo, voice, chat, and WhatsApp meal logging on PostgreSQL and Next.js.

## What I Build

- **Agent runtimes and harnesses**: tool execution, context management, memory, delegation, approvals, retries, long-running workflows, and human-in-the-loop paths.
- **RAG and knowledge systems**: multi-tenant ingestion, semantic and keyword retrieval, vector indexes, scoped memory, fault-tolerant embedding jobs, and retrieval quality checks.
- **Production backends**: APIs, workers, queues, WebSockets, WebRTC, database design, monitoring, rollback, CI/CD, and cloud deployments.
- **Product systems end to end**: from ambiguous requirements to architecture, implementation, debugging, performance work, and launch.

## Production Proof

- Built the core harness for a production multi-agent platform from scratch inside a small engineering team.
- Reworked agent execution around stateless workers, durable run state, idempotent operations, execution journals, and retry-safe recovery.
- Operate 10 concurrent production services across VM fleets, containers, and serverless paths.
- Reduced a critical API path from about 7 seconds to 400 ms through query-plan analysis, indexing, request-path refactoring, and caching.
- Improved a Next.js application by roughly 50% with bundle analysis, dynamic imports, rendering optimization, and caching changes.
- Learned Java/Spring Boot in about three weeks to help lead a four-month enterprise delivery.

## Other Public Work

- **[ScamGuardian](https://github.com/Shreyaan/ScamGaurdian)**: Chrome extension for spotting potentially fraudulent websites using URL analysis, scanning APIs, and warning flows.
- **[Modern Developer Toolkit](https://github.com/Shreyaan/modern-developer-toolkit)**: curated map of modern tools across AI, databases, infrastructure, deployment, observability, and product engineering.

## Stack I Reach For

- **Languages**: TypeScript, Python, Java, JavaScript
- **Backend**: Bun, Node.js, Hono, ElysiaJS, FastAPI, Express, Spring Boot
- **Data and async**: PostgreSQL, pgvector, MongoDB, Redis, Weaviate, RabbitMQ, Amazon SQS, background workers, webhooks
- **AI systems**: agent harnesses, tool orchestration, RAG, embeddings, memory, evals, model routing, token/cost visibility
- **Infra**: AWS, GCP, Docker, Linux, GitHub Actions, CI/CD, VM fleet management, monitoring, rollback

## A Few Things I Care About

- Simple systems that are easy to reason about under pressure.
- Explicit boundaries over implicit magic.
- Observability before guesswork.
- Latency, cost, and failure modes as first-class product concerns.
- Shipping the boring reliability work that makes ambitious products feel calm.

---

## Commit Activity

<p align="center">
  <img src="https://wakatime.com/share/@shreyaans20/e4982542-6255-488e-adfa-682c91a45450.png" alt="Shreyaan's WakaTime activity graph" />
</p>
