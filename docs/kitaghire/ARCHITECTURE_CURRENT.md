# KITAghire / College Portal (CareerLink) — Current Production Architecture

> [!NOTE]
> Verified against `server/index.ts`, `server/db.ts`, `server/auth.ts`, `server/security.ts`, `server/csrf.ts`, `server/backup.ts`, `server/email.ts`, `shared/schema.ts`, and `package.json`.

---

## 1. Runtime & Database Topology

| Component | Configuration |
| :--- | :--- |
| **PM2 Process** | `college-portal` (`fork` mode, `instances: 1`, `script: ./dist/index.js`, `max_memory_restart: 1G`, `PORT=8080` prod / `9000` dev) |
| **PostgreSQL 18** | Shared `kitaghire` database with multi-schema search path: `?options=-csearch_path=portal,core,public` |
| **Pool Config (`server/db.ts`)** | `pg.Pool`: `max: 20`, `min: 2`, `connectionTimeoutMillis: 10000`, `idleTimeoutMillis: 30000`, `allowExitOnIdle: true` |
| **CORS & Proxy Policy** | `trust proxy = 1`, `/api` `Cache-Control: no-store`, origin allowlist for `kitaghire.in`, `*.kitaghire.in`, LAN private IPs, and `localhost` |
| **Transactional Email (`server/email.ts`)** | Round-robin `BREVO_API_KEYS` + SMTP (`smtp.brevo.com:587`, `no-reply@kitaghire.in`) with HTML escaping & CRLF subject sanitization |
| **Payments** | Razorpay integration (`RAZORPAY_KEY_ID` / `VITE_RAZORPAY_KEY_ID`) allowed in custom `securityHeaders` CSP |

---

## 2. Authentication, Security & Multi-App Identity Compatibility

- **Multi-Format Password Verification (`server/auth.ts`):**
  - Supports **Argon2id** (`$argon2...`, `kitaghire` unified standard), **Bcrypt** (`$2a$/$2b$/$2y$`), and legacy **Scrypt** (`hex.salt`) so accounts work seamlessly across `college_portal` (`:8080`) and `skillnox_ai` (`:5070`).
  - Password creation enforces complexity (`>=8` chars, uppercase, lowercase, digit) via `validatePasswordComplexity`.
- **Middleware & XSS/CSRF Controls:**
  - `helmet` (with HSTS disabled on plain HTTP LAN and custom CSP managed by `securityHeaders` in `server/security.ts`), `cors`, `compression`, timing-safe CSRF token protection in `server/csrf.ts`, RBAC (`requireRole`), `validateFileUpload` (`10MB` max, MIME & path traversal guards), `audit.ts` (`audit_logs`), `request-logger.ts`, and client-side `safeHref()` URL protocol filtering (`http:`, `https:`, `mailto:`, `tel:`, relative paths only).

---

## 3. Core Modules & Automated Jobs

- **TPO & Placement Management:** Students (`students`), alumni (`alumni`), placement drives (`events`, `drive_registrations`, `important_notifications`, `placement_stuff`, `debarred_students`), eligibility filtering (`/api/events/:id/eligible-students`), document migration (`migrate-docs-to-db.ts`, `migrate-docs-to-files.ts`), and Excel/PDF exports (`exceljs`, `pdfkit`, `jspdf`, `docx`).
- **Skillnox Assessment Portal Integration:** `SkillnoxButton` links students cleanly into Skillnox / Skillnox.AI with `safeHref()` validation, plus optional static hosting via `SKILLNOX_PATH`.
- **NSS Management Module (`client/src/pages/nss/`):** Blood donor registry (`nss_donors`), settings (`nss_settings`), blood requests (`nss_blood_requests`), campaigns (`nss_campaigns`), transactions (`nss_transactions`), and PO reports (`nss_reports`).
- **Training Module:** Attendance tracking (`training_attendance`), assessments (`training_tests`), and results (`training_test_results`).
- **Scheduled Background Automation (`server/index.ts`):**
  - `scheduleDailyBackup()` (`server/backup.ts` + `scripts/kitaghire_backup_restore.cjs` `npm run backup:kitaghire`, PG 18 `pg_dump`, default `BACKUP_RETENTION_DAYS=7`)
  - `scheduleYearIncrement()` (annual May 1st academic year rollover guarded by `last_year_increment_year`)
- **ExamCell Sync (`scripts/sync_cgpa_from_examcell.cjs`):** `npm run sync:cgpa` synchronizes B.Tech CGPA, percentage, and active backlogs from ExamCell into `portal.students` and `core.students` (counting only failed theory subjects, excluding labs/workshops).

---

## 4. Verified Drizzle Schema (`23` Tables in `shared/schema.ts`)

`users`, `session`, `news`, `events`, `students`, `alumni`, `attendance`, `hero_notifications`, `important_notifications`, `drive_registrations`, `placement_stuff`, `debarred_students`, `nss_donors`, `nss_settings`, `nss_blood_requests`, `nss_campaigns`, `nss_transactions`, `nss_reports`, `audit_logs`, `import_logs`, `training_attendance`, `training_tests`, `training_test_results`.
