# Skillnox Contest Platform — Current Production Architecture

> [!NOTE]
> Verified against `ecosystem.config.cjs`, `server/index.ts`, `server/db.ts`, `server/nvidia-proctor.ts`, `server/repo-runner.ts`, and `shared/schema.ts`.

---

## 1. Runtime & Infrastructure Topology

| Component | Configuration |
| :--- | :--- |
| **Application Server** | PM2 `skillnox-prod` (`cluster` mode, `instances: 4`, `script: dist/index.js`, `PORT=3000`, `wait_ready: true`, `kill_timeout: 4000`, `keepAliveTimeout=120s`, `headersTimeout=125s`) |
| **Node Memory Tuning** | `--max-old-space-size=1536 --max-semi-space-size=64 --expose-gc`, `UV_THREADPOOL_SIZE=64` |
| **Redis Container** | Dedicated Docker `skillnox-redis` (`redis:7-alpine`, `127.0.0.1:6381:6379`, `512mb` `volatile-lru`, `REDIS_URL=redis://localhost:6381`, fail-fast circuit breaker) |
| **Database** | PostgreSQL 18 (`kitaghire` on `:5432`, optional Docker `postgres:16-alpine` on `:5433`), `pg.Pool` (`max: Math.min(20, DB_POOL_MAX \|\| 12)`, `min: 4`, `application_name: skillnox_ultra`, `statement_timeout=10000`, `idle_in_transaction_session_timeout=10000`) |
| **Background Worker** | `startWorker(io)` in `server/queue.ts` (Socket.IO `leaderboard-update` broadcast every `30s` + expired `/tmp` execution dir cleanup every `10m`) |
| **Execution Sandbox Cap** | `MAX_CONCURRENT_EXECUTIONS=3`, `repo-runner.ts` `AsyncSemaphore(MAX_CONCURRENT_REPO_RUNS=4, MAX_REPO_QUEUE=50)`, Docker images `skillnox-sandbox:latest` & `skillnox-repo-sandbox:latest` (`USER 65534:65534`) |

---

## 2. AI Proctoring, Security, Grading & Repo Modules

- **Multimodal Proctoring (`server/nvidia-proctor.ts`):**
  - Round-robin NVIDIA NIM Vision pool (`NVIDIA_API_KEYS`, `meta/llama-3.2-11b-vision-instruct`) for snapshot phone/device verification.
  - Round-robin Groq Cloud Whisper STT pool (`GROQ_API_KEYS`, `whisper-large-v3-turbo`) for audio monitoring.
  - Admin-only sandboxed proctor evidence route (`/uploads/proctor` with `nosniff`, `attachment`, `default-src 'none'; sandbox`).
- **Transport & Client Security (`server/index.ts`, `client/src/anti-cheat-init.ts`):**
  - Origin / Referer / `Sec-Fetch-Site: cross-site` CSRF defense on cookie-backed `/api` mutations.
  - Externalized anti-cheat keyboard/contextmenu listener (`anti-cheat-init.ts`) and SRI `integrity` hash on Monaco Editor loader (`client/index.html`).
- **Modular Routes (`server/routes/`):**
  - `server/routes/assess.ts` — Token-based assessment invitations, candidate registration, terms acceptance, precheck & timed exam launch (`assessment_invitations`).
  - `server/routes/sections.ts` — Multi-round sectioned contest navigation & section timers (`contest_sections`, `participant_section_states`).
  - `server/routes/repo.ts` & `server/routes/repo-ai.ts` — Repo-IDE challenges (`repo_challenges`, `repo_submissions`), Redis draft persistence, `repo-runner.ts` Mocha sandbox, guardrailed Groq/NVIDIA coding assistant, and work-simulation grading (`sim-grader.ts`).
- **Email Notifications (`server/email.ts`):** Brevo API v3 round-robin key pool (`BREVO_API_KEYS`, 10 sends/s limiter).

---

## 3. Verified Drizzle Schema (`15` Tables in `shared/schema.ts`)

`sessions`, `users`, `contests`, `problems`, `test_cases`, `mcq_questions`, `submissions`, `contest_participants`, `student_question_orders`, `proctoring_events`, `assessment_invitations`, `contest_sections`, `participant_section_states`, `repo_challenges`, `repo_submissions`.

---

## 4. Build, Test & Zero-Downtime PM2 Commands

```powershell
cd C:\Users\Admin\Documents\skillnox
npm run check
npm run build
pm2 reload skillnox-prod --update-env
```
