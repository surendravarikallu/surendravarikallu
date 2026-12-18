# Database Schema — Skillnox.AI Platform

This document describes the complete **PostgreSQL 18 (`kitaghire`)** database schema powering **Skillnox.AI** across **17 Drizzle ORM tables** defined in [`shared/schema.ts`](https://github.com/surendravarikallu/skillnox_ai/blob/main/shared/schema.ts). All primary keys use `VARCHAR` UUIDs (`gen_random_uuid()`) with indexed foreign keys and cascading deletes.

---

## Entity Relationship Overview

```
┌──────────┐       ┌──────────────┐       ┌─────────────────────┐
│  users   │──1:N──│  interviews  │──1:N──│ interview_questions │
└──────────┘       └──────────────┘       └─────────────────────┘
     │                    │
     │                    ├──1:N── proctoring_logs
     │                    └──0:1── interview_slots
     ├──1:N── resumes ◄─────── 0:N ──┐
     ├──1:N── career_applications ───┼──N:1── scanned_jobs
     ├──1:N── job_descriptions
     ├──1:N── personality_assessments
     ├──1:N── placement_probabilities
     └──1:N── gd_sessions

Standalone / Operations Tables:
  • sessions · system_logs · global_settings · daily_analytics · scheduled_campaigns
```

---

## Complete Table Catalog (`17` Tables in `shared/schema.ts`)

| # | Table | Purpose | Key Columns & Indexes |
|:-:|:---|:---|:---|
| 1 | `sessions` | Express session compatibility store (JWT auth primary) | `sid` (PK), `sess` (`JSONB`), `expire` (`IDX_session_expire`) |
| 2 | `users` | Student & admin accounts + slot scheduling metadata | `id` (PK), `email` (UQ), `password_hash`, `roll_number` (`idx_users_roll_number`), `role`, `department`, `slot_date` (`idx_users_slot_date`), `slot_start_time`, `slot_end_time`, `slot_status`, `interview_count` |
| 3 | `resumes` | Parsed resume extractions & deterministic/AI ATS scoring | `id` (PK), `user_id` (FK → `users`, `idx_resumes_user_id`), `file_name`, `parsed_data` (`JSONB` incl. `contentHash`), `skills[]`, `experience`, `education`, `overall_score` |
| 4 | `job_descriptions` | Individual JD matching analyses & skill gap breakdowns | `id` (PK), `user_id` (FK → `users`, `idx_job_descriptions_user_id`), `title`, `company`, `required_skills[]`, `match_score`, `skill_gaps[]`, `parsed_data` |
| 5 | `scanned_jobs` | Shared India-curated Career-Ops job catalog (deduped across 67 boards) | `id` (PK), `dedup_key` (`scanned_jobs_dedup_key_uidx`), `canonical_url`, `source_url`, `jd_content_hash`, `jd_simhash` (`idx_scanned_jobs_simhash`), `ats` (`idx_scanned_jobs_ats`), `company`, `title`, `location`, `archetype`, `experience_band`, `must_have_skills[]`, `nice_to_have_skills[]`, `jd_text`, `clean_jd_text`, `live_status`, `is_pinned`, `is_archived`, `posted_at` |
| 6 | `career_applications` | Per-student job evaluations, tailored CVs & fact-gate verdicts | `id` (PK), `user_id` (FK → `users`), `resume_id` (FK → `resumes`), `scanned_job_id` (FK → `scanned_jobs`), `resume_content_hash`, `jd_content_hash`, `career_ops_score` (1.0–5.0), `decision`, `decision_band`, `confidence_tier`, `legitimacy_tier`, `baseline_match_score`, `tailored_match_score`, `tailored_career_ops_score`, `matched_keywords[]`, `missing_keywords[]`, `evaluation_report` (`JSONB`), `tailored_pdf_path`, `fact_gate_result` (`JSONB`), `status` |
| 7 | `interviews` | Multi-round mock interview sessions | `id` (PK), `user_id` (FK → `users`), `type`, `types` (`JSONB`), `difficulty`, `status`, `company`, `simulation_mode`, `current_round`, `round_results` (`JSONB`), `overall_score`, `share_token`, `is_shared`, `started_at`, `completed_at` |
| 8 | `proctoring_logs` | Camera/audio proctoring telemetry linked to interviews | `id` (PK), `interview_id` (FK → `interviews`), `timestamp`, `event_type`, `severity`, `metadata` (`JSONB`) |
| 9 | `interview_questions` | Per-question prompts, student answers, scores & AI feedback | `id` (PK), `interview_id` (FK → `interviews`), `question`, `round`, `expected_answer`, `user_answer`, `score`, `feedback`, `order_index` |
| 10 | `personality_assessments` | 4-axis psychometric assessment results | `id` (PK), `user_id` (FK → `users`), traits & dimension scores |
| 11 | `placement_probabilities` | Scikit-Learn 30/60/90-day placement predictions | `id` (PK), `user_id` (FK → `users`), `probability_30_days`, `probability_60_days`, `probability_90_days`, `confidence`, `recommendations[]` |
| 12 | `gd_sessions` | Group discussion transcripts & evaluation scores | `id` (PK), `user_id` (FK → `users`), `topic`, `transcript`, `leadership_score`, `overall_score` |
| 13 | `system_logs` | Operational audit & error log records | `id` (PK), log metadata |
| 14 | `global_settings` | Admin key-value platform configuration flags | `id` (PK), `key`, `value`, `description` |
| 15 | `interview_slots` | Scheduled interview time windows | `id` (PK), `start_time`, `end_time`, `is_booked`, `booked_by_user_id` (FK → `users`), `interview_id` (FK → `interviews`) |
| 16 | `daily_analytics` | Aggregated daily KPIs for admin dashboards | `id` (PK), `date` (UQ), `total_interviews`, `avg_duration_minutes`, `peak_hour`, `total_users`, `ai_service_uptime` |
| 17 | `scheduled_campaigns` | Automated department placement drive campaigns | `id` (PK), `title`, `company`, `difficulty`, `simulation_mode`, `branch`, `scheduled_at`, `status` |

---

## Core Career-Ops & Interview Tables Detail

### `scanned_jobs` (Shared Global Catalog)
Avoids re-scraping or re-parsing job descriptions per student by storing canonical, SimHash/SHA-deduped India postings across 67 curated enterprise and Wellfound startup boards:
- Composite feed index `idx_scanned_jobs_feed` on `(live_status, is_archived, experience_band, posted_at)`
- Pinned feed index `idx_scanned_jobs_pinned_feed` on `(is_pinned, live_status, is_archived)`
- SimHash near-duplicate lookup `idx_scanned_jobs_simhash` and unique `scanned_jobs_dedup_key_uidx` on `dedup_key`

### `career_applications` (Per-Student Evaluation & Tailored CV Output)
- Stores both **original baseline scores** (`baseline_match_score`, `career_ops_score`) and **post-tailoring scores** (`tailored_match_score`, `tailored_career_ops_score`) along with deterministic `fact_gate_result` verification before PDF download.
- Indexed on `user_id`, `(user_id, created_at)`, and `scanned_job_id`.

### `pg.Pool` & PostgreSQL 18 Tuning (`server/db.ts`)
- Pool cap: `max: 20` connections per PM2 worker (shared across 4 cluster workers on `kitaghire` DB), `keepAlive: true`, `connectionTimeoutMillis: 10000`, `statement_timeout: 20000`, `query_timeout: 25000`.
- Schema management via `drizzle-kit push` / `drizzle-kit generate` + `drizzle-kit migrate`.
