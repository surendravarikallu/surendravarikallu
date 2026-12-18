# KITAghire / College Portal — Database Schema (PostgreSQL 18)

This document defines the **23 relational Drizzle ORM tables** in `shared/schema.ts`, deployed on **PostgreSQL 18** (`kitaghire` database with `?options=-csearch_path=portal,core,public`) via `pg.Pool` (`server/db.ts`: `max: 20`, `min: 2`, `connectionTimeoutMillis: 10000`, `idleTimeoutMillis: 30000`).

---

## Entity Relationship Overview

```
┌──────────┐       ┌────────────────────────┐       ┌─────────────────────────┐
│  users   │       │        students        │──1:N──│   drive_registrations   │
└──────────┘       │ (profile, CGPA, placed)│       └────────────┬────────────┘
                   └──────┬──────────┬──────┘                    │ N:1
                          │          │                  ┌────────▼────────────────┐
                          │ 1:N      │ 1:N              │ important_notifications │
                          │          │                  └─────────────────────────┘
             ┌────────────▼───┐   ┌──▼──────────────────────┐
             │  attendance    │   │  training_attendance /  │
             │  (N:1 events)  │   │  training_test_results  │
             └────────────────┘   └────────────┬────────────┘
                                               │ N:1
                                        ┌──────▼─────────┐
                                        │ training_tests │
                                        └────────────────┘

NSS & Operations Tables:
  • alumni · news · hero_notifications · placement_stuff · debarred_students
  • nss_donors · nss_settings · nss_blood_requests · nss_campaigns · nss_transactions · nss_reports
  • session · audit_logs · import_logs
```

---

## Complete Table Catalog (`23` Tables)

### 1. Identity, Session & Governance (`4` Tables)
| Table | Purpose | Key Columns & Indexes |
|---|---|---|
| `users` | Admin, TPO, and coordinator login accounts | `id` (PK), `username` (UQ), `name`, `password` (Argon2id/Bcrypt/Scrypt), `role`, `created_at` |
| `session` | Express session store (`connect-pg-simple`) | `sid` (PK), `sess` (`json`), `expire` |
| `audit_logs` | Immutable security & CRUD trail | `id`, `user_id` (`audit_logs_user_idx`), `username`, `action` (`audit_logs_action_idx`), `resource`, `resource_id`, `details` (`json`), `ip_address`, `user_agent`, `status`, `created_at` (`audit_logs_created_at_idx`) |
| `import_logs` | Bulk CSV/Excel import run ledger | `id`, `user_id`, `username`, `type` (`import_logs_type_idx`), `file_name`, `imported`, `errors_count`, `error_details` (`json`), `status`, `created_at` |

### 2. Students, Alumni & TPO Placement Lifecycle (`10` Tables)
| Table | Purpose | Key Columns & Indexes |
|---|---|---|
| `students` | Master student academic, backlog, contact, and placement record | `id`, `name`, `roll_number` (UQ), `branch`, `year`, `batch`, `academic_year`, `email`, `phone`, `photo_url`, `selected`, `company_name`, `package` (`numeric`), `role`, `drive_details`, `drive_decision`, `tenth_percentage`, `inter_percentage`, `diploma_percentage`, `btech_percentage`, `btech_cgpa`, `appar_id`, `offer_letter_url`, `id_card_url` |
| `alumni` | Graduated student career & higher-education tracking | `id`, `name`, `roll_number` (`alumni_roll_number_idx`), `pass_out_year` (`alumni_pass_out_year_idx`), `current_status` (`higher_education`/`job`), `company`, `package`, `role`, `offer_letter_url`, `admission_letter_url`, `email` |
| `events` | Campus drives, workshops & placement events | `id`, `title`, `description`, `company`, `start_date` (`events_start_date_idx`), `end_date` (`events_end_date_idx`), `attachment_url`, `notification_link` |
| `attendance` | Event-wise student attendance | `id`, `event_id` (FK → `events`, `attendance_event_id_idx`), `student_name`, `roll_number` (`attendance_roll_number_idx`), `branch`, `year`, `batch`, `marked_by`, `marked_at` |
| `news` | Portal announcements & placement drive updates | `id`, `title`, `content`, `is_drive`, `company_name`, `link`, `stage_title`, `eligible_roll_numbers`, `drive_date` |
| `hero_notifications` | Homepage marquee / hero alert banners | `id`, `title`, `type`, `link`, `icon`, `created_at`, `updated_at` |
| `important_notifications` | Drive forms, eligibility gates & deadlines | `id`, `title`, `type`, `link`, `description`, `company_name`, `stage_title`, `eligible_roll_numbers`, `drive_date`, `is_drive`, `form_config` (`json`), `eligibility_criteria` (`json`), `open_upto`, `is_form_open` |
| `drive_registrations` | Student drive applications & round statuses | `id`, `notification_id` (FK → `important_notifications`), `student_id` (FK → `students`), `status` (`applied`/`selected`/`not_selected`), `form_data` (`json`); UQ `drive_registrations_notif_student_uq` |
| `placement_stuff` | Categorized preparation folders, PDFs & study links | `id`, `title`, `description`, `folder` (`placement_stuff_folder_idx`), `sub_folder` (`placement_stuff_subfolder_idx`), `link`, `pdf_url` |
| `debarred_students` | TPO-debarred roll numbers excluded from drive eligibility | `id`, `roll_number` (UQ), `student_name`, `branch`, `reason`, `order_reference`, `added_by`, `is_active` |

### 3. Training Tracking (`3` Tables)
| Table | Purpose | Key Columns & Indexes |
|---|---|---|
| `training_attendance` | Daily training session presence | `id`, `student_id` (FK → `students`, `training_attendance_student_idx`), `roll_number` (`training_attendance_roll_number_idx`), `date` (`training_attendance_date_idx`), `status` (`present`/`absent`) |
| `training_tests` | Scheduled CRT / aptitude / technical training tests | `id`, `test_name`, `test_date`, `total_marks`, `created_at` |
| `training_test_results` | Student scores & attendance per training test | `id`, `test_id` (FK → `training_tests`), `student_id` (FK → `students`), `roll_number`, `attended`, `score` |

### 4. NSS Cell Operations (`6` Tables)
| Table | Purpose |
|---|---|
| `nss_donors` | Registered student blood donors & availability status |
| `nss_settings` | NSS cell configuration key-value controls |
| `nss_blood_requests` | Emergency & hospital blood request tickets |
| `nss_campaigns` | NSS outreach & blood donation campaigns |
| `nss_transactions` | Razorpay-supported NSS fund/activity ledger |
| `nss_reports` | Monthly & annual NSS PO compliance reports |
