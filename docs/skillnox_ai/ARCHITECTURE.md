# System Architecture — Skillnox.AI Platform

> **Related Deep-Dives:**
> - [Architecture, Benchmarks & Load-Test Dossier](./ARCHITECTURE_AND_BENCHMARKS.md)
> - [Full Load & Stress Test Report (k6 v0.54.0)](./LOAD_TEST_REPORT.md)
> - [Cloud AI Models Architecture](./README_AI_MODELS.md)
> - [Career-Ops India Scanner & CV Engine](./CAREER_OPS_AND_SCANNER.md)
> - [Redis & High-Concurrency Architecture](./REDIS_AND_SCALING_ARCHITECTURE.md)

## Overview

**Skillnox.AI** is a multi-tier, cloud-AI-pooled placement readiness, mock interview, and Career-Ops job intelligence platform serving [skillnoxai.kitaghire.in](https://skillnoxai.kitaghire.in) (`https://github.com/surendravarikallu/skillnox_ai`).

The platform consists of four main layers:
1. **Frontend SPA** (React 18, TypeScript, Vite, Tailwind CSS, Radix UI, Framer Motion)
2. **Backend Cluster** (`skillnoxai-prod` — PM2 4-worker cluster on Node.js 22 / Express / TypeScript `:5070`, WebSocket `/ws/interview`, off-thread `BcryptWorkerPool` & PDF extraction workers, `$O(\log N)$` `EvaluationQueue`, and embedded `Career-Ops` service at commit `9480835ca`)
3. **Dual Cloud AI Microservice Tier** (`skillnox-ai-engine` `:8060` + `skillnox-ai-engine-standby` `:8061`, Python FastAPI, `asyncio.Semaphore(150)`, Groq Cloud + NVIDIA NIM failover, zero local Ollama weights or fallback in production)
4. **Data & Caching Layer** (PostgreSQL 18 `kitaghire` with `17` Drizzle ORM tables + dedicated Docker Redis 7 `:6382` for SWR snapshots, distributed Lua locks, Pub/Sub cache invalidation, and shared API key `429` cooldowns)

---

## High-Level System Architecture

```mermaid
flowchart LR
  U["Students / Admins<br/>React 18 + WebSocket"] --> CF["Cloudflare Tunnel<br/>skillnoxai.kitaghire.in"]
  CF --> EX

  subgraph Node["PM2 cluster, 4 workers (:5070)"]
    EX["Express REST + /ws/interview<br/>+ Off-Thread Bcrypt & PDF Workers"]
    EQ["EvaluationQueue<br/>O(log N) max-heap, 8 concurrent/worker,<br/>3 retries, 5s x attempt backoff,<br/>cap 2,000 then load-shed"]
    CO["Career-Ops service<br/>services/career-ops @ 9480835ca<br/>67 curated India boards + Typst/PDF CVs"]
    BR["AI bridge server/pythonAI.ts<br/>round-robin + 10s unhealthy failover"]
    EX --> EQ --> BR
    EX --> CO -->|"/v1/chat/completions"| BR
  end

  BR --> P1["FastAPI :8060<br/>asyncio.Semaphore(150)"]
  BR --> P2["FastAPI :8061 (standby)<br/>asyncio.Semaphore(150)"]
  P1 & P2 -->|"1. primary"| GQ["Groq Cloud: openai/gpt-oss-20b<br/>+ whisper-large-v3-turbo"]
  P1 & P2 -->|"2. on 429 / oversize"| NV["NVIDIA NIM: nemotron-3.5-bolt-e4b<br/>+ llama-3.2-11b-vision"]
  EX & CO --> PG[("PostgreSQL 18 'kitaghire'<br/>17 Drizzle tables")]
  EX & CO & P1 & P2 <--> RD[("Docker Redis 7 :6382<br/>SWR cache, Lua locks,<br/>shared 429 key cooldowns")]
```

---

## Multi-Round Interview Simulation Flow

```mermaid
sequenceDiagram
    participant S as Student Browser
    participant N as Node PM2 Cluster (:5070)
    participant Q as EvaluationQueue (Max-Heap)
    participant P as FastAPI (:8060 / :8061)
    participant C as Groq / NVIDIA NIM Cloud

    S->>N: POST /api/interviews (Create session)
    S->>N: POST /api/interviews/:id/start (Fetch sanitized questions)
    S->>N: POST /api/interviews/:id/answer (Submit answer)
    N->>N: Single-RTT atomic UPDATE + JOIN check
    N->>Q: enqueue(priority, seq) -> Ack ~4 ms p50
    Q->>P: Evaluate answer (Semaphore 150)
    P->>C: Groq gpt-oss-20b (Failover -> NVIDIA NIM on 429)
    C-->>P: JSON Score + Strengths + Improvements
    P-->>Q: Result cached (ai:eval:{sha256})
    Q->>N: Persist question score
    S->>N: POST /api/interviews/:id/complete (Aggregate scorecard & email)
```

---

## Cloud AI Evaluation & Verification Benchmarks (`2026-12-17 -> 2026-12-18`)

- **LLM Migration (`benchmark_llm_migration.py`):**
  - Historical local CPU baseline (`skillnox-qwen:latest`, qwen2 `8.2B` `Q4_K_M`, `5.0 GB` via Ollama): `3.17–3.74 tokens/s` (`~32.7–61.6 s` per 100-token reply). Ollama fallback was completely removed from production.
  - Production Cloud router (`30` uncached runs, Groq `openai/gpt-oss-20b` primary): **`p50 = 669 ms`**, **`p95 = 976 ms`**, **`0` errors**. NVIDIA NIM direct (`nemotron-3.5-bolt-e4b`, `10` runs): **`p50 = 1,402 ms`**, **`p95 = 1,715 ms`**.
- **Load & Soak Testing (`k6 v0.54.0`):**
  - **50-Minute Mock Cluster Soak (`mock_50m`, `5 → 50 → 300 → 700 → 1,000` VUs sustained `16m` + `5m` clean drain):** **`126,909` HTTP requests**, **`56,404` answers evaluated**, **`14,101` completed interviews**, **`0` interrupted iterations**, **`0.000%` flow error rate**, Login `p99 = 38.0 ms`, Answer Ack `p99 = 18.0 ms`, Scorecard E2E `p99 = 530.0 ms`, `maxQueuePending = 0`.
  - **Real Cloud Failover Smoke (`real_cloud_small`, `8` VUs, `3m`, live Groq + NVIDIA):** `12` completed scorecards, **`0.000%` flow error rate**, `0` HTTP `429`s, Scorecard E2E `p95 = 2,591.4 ms`.
- **Unit & Route Verification:** `17/17` PyTest tests passing across `models.llm_models`, `services.api_service`, and `utils.redis_cache`.

---

## Deployment Architecture

| Service | Host Port | Management | Memory / Concurrency Notes |
|---|---|---|---|
| **Node.js Backend (`skillnoxai-prod`)** | `5070` | PM2 cluster (`4` workers) | Off-thread bcrypt (`2`/worker) & PDF (`4`/worker), `EvaluationQueue` concurrency `8`/worker |
| **Python AI Service (`skillnox-ai-engine`)** | `8060` | PM2 `fork` (Uvicorn) | `asyncio.Semaphore(150)`, shared `httpx` pool, Groq + NVIDIA NIM |
| **Python AI Standby (`skillnox-ai-engine-standby`)** | `8061` | PM2 `fork` (Uvicorn) | Automatic round-robin + `10s` unhealthy circuit failover from `pythonAI.ts` |
| **PostgreSQL 18 (`kitaghire`)** | `5432` | Windows Service | `17` tables, `pg.Pool` `max: 20`/worker, `effective_cache_size = 8GB` |
| **Redis 7 (`skillnoxai-redis`)** | `6382` | Docker (`redis:7-alpine`) | `512mb` `allkeys-lru`, AOF `everysec`, Pub/Sub + Lua locks + `429` key cooldowns |
| **Cloudflare Tunnel (`cloudflared`)** | Public HTTPS | Windows Service | Proxies `https://skillnoxai.kitaghire.in` to `:5070` |
