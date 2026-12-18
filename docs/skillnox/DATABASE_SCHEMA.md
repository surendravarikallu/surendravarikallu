# Skillnox Database Schema & Relational Specifications

This document defines the relational database architecture for the Skillnox Contest & Technical Assessment Platform, running on **PostgreSQL 18** (`kitaghire` production database, with optional `postgres:16-alpine` local container in `docker-compose.yml`). It covers all **15 verified Drizzle ORM tables** in `shared/schema.ts`, entity relationships, indexes, and connection pooling parameters.

---

## 1. Entity Relationship Design (ERD)

The diagram below represents the core tables and relationships that govern contests, user authentication, coding and MCQ tasks, student performance, and anti-cheat tracking.

```mermaid
erDiagram
    users {
        varchar id PK
        varchar username UK
        varchar email UK
        varchar first_name
        varchar last_name
        varchar password
        varchar role
        varchar student_id
        varchar profile_image_url
        integer year
        varchar branch
        varchar section
        timestamp created_at
        timestamp updated_at
    }
    
    contests {
        varchar id PK
        varchar title
        text description
        timestamp start_time
        timestamp end_time
        integer duration_minutes
        boolean is_active
        integer pass_percentage
        varchar created_by FK
        integer target_year
        varchar target_branch
        jsonb target_sections
        boolean is_public
        boolean randomize_questions
        boolean randomize_options
        varchar parent_contest_id FK
        integer clone_sequence
        timestamp created_at
    }
    
    problems {
        varchar id PK
        varchar contest_id FK
        varchar title
        text description
        varchar difficulty
        integer points
        integer time_limit_ms
        integer memory_limit_mb
        integer order_index
        timestamp created_at
    }
    
    test_cases {
        varchar id PK
        varchar problem_id FK
        text input
        text expected_output
        boolean is_visible
        integer points
        integer order_index
    }
    
    mcq_questions {
        varchar id PK
        varchar contest_id FK
        text question
        text explanation
        jsonb options
        jsonb correct_answers
        boolean is_multiple_choice
        integer points
        integer order_index
        timestamp created_at
    }
    
    submissions {
        varchar id PK
        varchar user_id FK
        varchar problem_id FK
        varchar mcq_question_id FK
        varchar contest_id FK
        text code
        varchar language
        jsonb selected_answers
        varchar status
        integer score
        integer execution_time_ms
        integer memory_usage_mb
        timestamp submitted_at
    }
    
    contest_participants {
        varchar id PK
        varchar contest_id FK
        varchar user_id FK
        timestamp joined_at
        timestamp submitted_at
        integer total_score
        integer tab_switches
        boolean is_disqualified
    }

    student_question_orders {
        varchar id PK
        varchar contest_id FK
        varchar user_id FK
        jsonb problem_order
        jsonb mcq_order
        jsonb mcq_option_orders
        timestamp created_at
    }

    proctoring_events {
        varchar id PK
        varchar contest_id FK
        varchar user_id FK
        varchar event_type
        real confidence
        boolean ai_verified
        jsonb ai_response
        text transcript
        varchar snapshot_path
        varchar audio_path
        timestamp created_at
    }

    assessment_invitations {
        varchar id PK
        varchar contest_id FK
        varchar email
        varchar token UK
        varchar status
        timestamp expires_at
        jsonb student_data
        timestamp terms_accepted_at
        timestamp precheck_passed_at
        varchar user_id FK
        varchar claimed_session_id
        timestamp created_at
    }

    contest_sections {
        varchar id PK
        varchar contest_id FK
        integer order_index
        varchar title
        varchar section_type
        integer duration_seconds
        boolean is_timed
        boolean lock_on_advance
        integer run_cooldown_seconds
        varchar ai_assistant_mode
        jsonb config
    }

    participant_section_states {
        varchar id PK
        varchar contest_id FK
        varchar user_id FK
        varchar section_id FK
        varchar status
        timestamp started_at
        timestamp expires_at
        timestamp locked_at
        integer score
        integer max_score
    }

    repo_challenges {
        varchar id PK
        varchar contest_id FK
        varchar section_id FK
        varchar title
        varchar template_key
        jsonb starter_files
        jsonb writable_paths
        jsonb grading_tests
        integer points
        integer time_limit_ms
    }

    repo_submissions {
        varchar id PK
        varchar user_id FK
        varchar contest_id FK
        varchar section_id FK
        varchar challenge_id FK
        jsonb files_snapshot
        jsonb test_summary
        varchar status
        integer score
        boolean is_final
        timestamp submitted_at
    }

    sessions {
        varchar sid PK
        jsonb sess
        timestamp expire
    }

    users ||--o{ contests : creates
    users ||--o{ submissions : makes
    users ||--o{ contest_participants : participates
    users ||--o{ student_question_orders : has_randomized
    users ||--o{ proctoring_events : flagged_in
    users ||--o{ participant_section_states : tracks
    users ||--o{ repo_submissions : submits
    contests ||--o{ problems : contains
    contests ||--o{ mcq_questions : contains
    contests ||--o{ submissions : receives
    contests ||--o{ contest_participants : has
    contests ||--o{ student_question_orders : structures
    contests ||--o{ proctoring_events : logs
    contests ||--o{ assessment_invitations : invites
    contests ||--o{ contest_sections : divides_into
    contests ||--o{ repo_challenges : includes
    contest_sections ||--o{ participant_section_states : tracks
    contest_sections ||--o{ repo_challenges : groups
    repo_challenges ||--o{ repo_submissions : graded_by
    problems ||--o{ test_cases : has
    problems ||--o{ submissions : receives
    mcq_questions ||--o{ submissions : receives
```

---

## 2. Database Schema DDL (PostgreSQL)

Below is the verified SQL DDL structure generated for our Drizzle ORM mappings.

```sql
-- 1. Enable UUID Extension if not already active
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 2. Sessions Storage (Express-Session fallback/persistence)
CREATE TABLE sessions (
    sid VARCHAR PRIMARY KEY,
    sess JSONB NOT NULL,
    expire TIMESTAMP NOT NULL
);
CREATE INDEX IDX_session_expire ON sessions(expire);

-- 3. Users Table
CREATE TABLE users (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR UNIQUE NOT NULL,
    email VARCHAR UNIQUE NOT NULL,
    first_name VARCHAR NOT NULL,
    last_name VARCHAR NOT NULL,
    password VARCHAR NOT NULL,
    profile_image_url VARCHAR,
    role VARCHAR NOT NULL DEFAULT 'student',
    student_id VARCHAR,
    year INTEGER,
    branch VARCHAR,
    section VARCHAR,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 4. Contests Table
CREATE TABLE contests (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR NOT NULL,
    description TEXT,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    duration_minutes INTEGER NOT NULL,
    is_active BOOLEAN DEFAULT FALSE,
    pass_percentage INTEGER DEFAULT 40,
    created_by VARCHAR NOT NULL REFERENCES users(id),
    target_year INTEGER,
    target_branch VARCHAR,
    target_sections JSONB,
    is_public BOOLEAN DEFAULT TRUE,
    randomize_questions BOOLEAN DEFAULT FALSE,
    randomize_options BOOLEAN DEFAULT FALSE,
    parent_contest_id VARCHAR REFERENCES contests(id) ON DELETE SET NULL,
    clone_sequence INTEGER DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 5. Problems Table
CREATE TABLE problems (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    title VARCHAR NOT NULL,
    description TEXT NOT NULL,
    difficulty VARCHAR NOT NULL CHECK (difficulty IN ('easy', 'medium', 'hard')),
    points INTEGER NOT NULL CHECK (points > 0),
    time_limit_ms INTEGER NOT NULL DEFAULT 5000,
    memory_limit_mb INTEGER NOT NULL DEFAULT 256,
    order_index INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_problems_contest ON problems(contest_id);

-- 6. Test Cases Table
CREATE TABLE test_cases (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    problem_id VARCHAR NOT NULL REFERENCES problems(id) ON DELETE CASCADE,
    input TEXT NOT NULL,
    expected_output TEXT NOT NULL,
    is_visible BOOLEAN NOT NULL DEFAULT FALSE,
    points INTEGER NOT NULL DEFAULT 0,
    order_index INTEGER NOT NULL
);
CREATE INDEX idx_test_cases_problem ON test_cases(problem_id);

-- 7. MCQ Questions Table
CREATE TABLE mcq_questions (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    question TEXT NOT NULL,
    explanation TEXT,
    options JSONB NOT NULL,
    correct_answers JSONB NOT NULL,
    is_multiple_choice BOOLEAN DEFAULT FALSE,
    points INTEGER NOT NULL,
    order_index INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_mcq_questions_contest ON mcq_questions(contest_id);

-- 8. Submissions Table
CREATE TABLE submissions (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    problem_id VARCHAR REFERENCES problems(id) ON DELETE SET NULL,
    mcq_question_id VARCHAR REFERENCES mcq_questions(id) ON DELETE SET NULL,
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    code TEXT,
    language VARCHAR,
    selected_answers JSONB,
    status VARCHAR NOT NULL,
    score INTEGER DEFAULT 0,
    execution_time_ms INTEGER,
    memory_usage_mb INTEGER,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_submissions_contest ON submissions(contest_id);
CREATE INDEX idx_submissions_user ON submissions(user_id);

-- 9. Contest Participants Table
CREATE TABLE contest_participants (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    user_id VARCHAR NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    submitted_at TIMESTAMP,
    total_score INTEGER DEFAULT 0,
    tab_switches INTEGER DEFAULT 0,
    is_disqualified BOOLEAN DEFAULT FALSE
);
CREATE UNIQUE INDEX idx_contest_participants_contest_user ON contest_participants(contest_id, user_id);
CREATE INDEX idx_contest_participants_user ON contest_participants(user_id);

-- 10. Student Question Orders Table
CREATE TABLE student_question_orders (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    user_id VARCHAR NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    problem_order JSONB,
    mcq_order JSONB,
    mcq_option_orders JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE UNIQUE INDEX uq_student_question_orders_contest_user ON student_question_orders(contest_id, user_id);

-- 11. Proctoring Events Table (NVIDIA Vision & Groq Whisper Logs)
CREATE TABLE proctoring_events (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id),
    user_id VARCHAR NOT NULL REFERENCES users(id),
    event_type VARCHAR NOT NULL, -- 'phone_detected' | 'voice_detected'
    confidence REAL,
    ai_verified BOOLEAN DEFAULT FALSE,
    ai_response JSONB,
    transcript TEXT,
    snapshot_path VARCHAR,
    audio_path VARCHAR,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_proctoring_events_contest_user ON proctoring_events(contest_id, user_id);
CREATE INDEX idx_proctoring_events_contest ON proctoring_events(contest_id);

-- 12. Assessment Invitations Table (Token-Based Invite Onboarding)
CREATE TABLE assessment_invitations (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id),
    email VARCHAR NOT NULL,
    token VARCHAR UNIQUE NOT NULL,
    status VARCHAR NOT NULL DEFAULT 'pending', -- pending | registered | terms_accepted | precheck_passed | started | completed | expired
    expires_at TIMESTAMP NOT NULL,
    student_data JSONB,
    terms_accepted_at TIMESTAMP,
    precheck_passed_at TIMESTAMP,
    user_id VARCHAR REFERENCES users(id),
    claimed_session_id VARCHAR,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_invitations_token ON assessment_invitations(token);
CREATE INDEX idx_invitations_contest ON assessment_invitations(contest_id);
CREATE UNIQUE INDEX uq_invitations_contest_email ON assessment_invitations(contest_id, email);

-- 13. Contest Sections Table (Multi-Round & Timed Section Control)
CREATE TABLE contest_sections (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    order_index INTEGER NOT NULL,
    title VARCHAR NOT NULL,
    description TEXT,
    section_type VARCHAR NOT NULL, -- 'coding' | 'repo' | 'work_sim' | 'work_style' | 'mcq' | 'survey'
    duration_seconds INTEGER NOT NULL DEFAULT 0,
    is_timed BOOLEAN NOT NULL DEFAULT FALSE,
    lock_on_advance BOOLEAN NOT NULL DEFAULT TRUE,
    run_cooldown_seconds INTEGER NOT NULL DEFAULT 0,
    ai_assistant_mode VARCHAR NOT NULL DEFAULT 'off', -- 'off' | 'guardrailed'
    config JSONB DEFAULT '{}'::jsonb,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_contest_sections_contest ON contest_sections(contest_id, order_index);

-- 14. Participant Section States Table
CREATE TABLE participant_section_states (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    user_id VARCHAR NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    section_id VARCHAR NOT NULL REFERENCES contest_sections(id) ON DELETE CASCADE,
    status VARCHAR NOT NULL DEFAULT 'not_started', -- 'not_started' | 'active' | 'locked' | 'expired'
    started_at TIMESTAMP,
    expires_at TIMESTAMP,
    locked_at TIMESTAMP,
    last_run_at TIMESTAMP,
    score INTEGER NOT NULL DEFAULT 0,
    max_score INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE UNIQUE INDEX uq_participant_section_state ON participant_section_states(contest_id, user_id, section_id);
CREATE INDEX idx_participant_section_contest_user ON participant_section_states(contest_id, user_id);

-- 15a. Repo Challenges Table (In-Browser Full-Stack Repo IDE Tasks)
CREATE TABLE repo_challenges (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    section_id VARCHAR REFERENCES contest_sections(id) ON DELETE CASCADE,
    title VARCHAR NOT NULL,
    readme_md TEXT NOT NULL,
    template_key VARCHAR NOT NULL DEFAULT 'moviedb-mern',
    starter_files JSONB NOT NULL,
    writable_paths JSONB NOT NULL,
    grading_tests JSONB NOT NULL,
    points INTEGER NOT NULL DEFAULT 100,
    time_limit_ms INTEGER NOT NULL DEFAULT 30000,
    order_index INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_repo_challenges_contest ON repo_challenges(contest_id, order_index);

-- 15b. Repo Submissions Table
CREATE TABLE repo_submissions (
    id VARCHAR PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    contest_id VARCHAR NOT NULL REFERENCES contests(id) ON DELETE CASCADE,
    section_id VARCHAR REFERENCES contest_sections(id) ON DELETE SET NULL,
    challenge_id VARCHAR NOT NULL REFERENCES repo_challenges(id) ON DELETE CASCADE,
    files_snapshot JSONB NOT NULL,
    test_summary JSONB NOT NULL,
    raw_output TEXT,
    status VARCHAR NOT NULL, -- 'passed' | 'partial' | 'failed' | 'error' | 'timeout'
    score INTEGER NOT NULL DEFAULT 0,
    is_final BOOLEAN NOT NULL DEFAULT FALSE,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_repo_submissions_lookup ON repo_submissions(contest_id, user_id, challenge_id);
```

---

## 3. Database Schema Interface Visualization
Below is a visual representation of the database tables and schemas as rendered inside a database administration dashboard.

![Database Schema Relations](./charts/db_schema.png)

---

## 4. Key Performance Tuning & Query Optimizations

### 4.1 Indexing Strategy for Concurrent Scales
- **Participant Verification**: The unique index `idx_contest_participants_contest_user` on `(contest_id, user_id)` guarantees that database lookups for active exam validation use high-speed index-only scans, bypassing expensive table sequential scans.
- **Leaderboard Queries**: Real-time ranking tables pull scores from `contest_participants`. A composite index on `(contest_id, total_score DESC)` allows PostgreSQL to fetch pre-sorted candidate rankings instantly for leaderboard rendering.
- **Randomized Order Syncing**: When question randomization is enabled, the composite index on `student_question_orders(contest_id, user_id)` allows instant retrieval of the student's custom layout.

### 4.2 Database Connection Configuration (`server/db.ts`)
To share PostgreSQL 18 headroom cleanly across PM2 cluster workers (`instances: 4`), `server/db.ts` configures `pg.Pool` with:
- **Client Pool size**: `max = Math.min(20, parseInt(DB_POOL_MAX))` (default `12`, `min: 4`, `idleTimeoutMillis: 30000`, `connectionTimeoutMillis: 15000`, `keepAlive: true`).
- **Session GUCs (`pool.on('connect')`)**: Non-Neon connections execute `SET synchronous_commit = off; SET statement_timeout = 10000; SET idle_in_transaction_session_timeout = 10000; SET work_mem = '4MB'; SET effective_cache_size = '128MB'; SET random_page_cost = 1.1;` to cap runaway queries at `10s` and optimize SSD index plans.
