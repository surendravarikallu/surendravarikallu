# KITAghire / CareerLink College Portal Documentation Hub

Documentation for the **KITAghire / KITS College Portal** (`college-portal` on port `8080`, `kitaghire` multi-schema PostgreSQL 18 ecosystem).

## Architecture & Current Implementations
- **[Current Production Architecture](./ARCHITECTURE_CURRENT.md)**: Live PM2 deployment (`PORT=8080`), multi-schema PostgreSQL 18 (`search_path=portal,core,public`), unified Argon2id/Bcrypt/Scrypt auth, NSS & Training modules, Razorpay integration, daily backup (`BACKUP_RETENTION_DAYS=7`) & May 1st year-increment schedulers, and ExamCell CGPA sync.
- **[Database Schema (`23` Tables)](./DATABASE_SCHEMA.md)**: Full Drizzle ORM table catalog across TPO, Training, NSS, and Audit/Import schemas.
- **[NSS PO Reports Code Review](./NSS_PO_REPORTS_CODE_REVIEW.md)**: Implementation review of NSS module workflows.
- **[System Design Document](./SYSTEM_DESIGN_DOCUMENT.md)**: Core architecture and component design.
- **[Deployment Guide](./DEPLOYMENT_GUIDE.md)**: Installation, configuration, and PM2 deployment.
- **[Performance Optimization](./PERFORMANCE_OPTIMIZATION.md)** & **[Security](./SECURITY.md)**: Query optimization, RBAC, timing-safe CSRF, custom CSP/HSTS, `10MB` upload guards, and `safeHref()` XSS defense.
- **[Year Increment System](./YEAR_INCREMENT_SYSTEM.md)**: Annual academic progression workflow.
- **[Testing Guide](./TESTING_GUIDE.md)** & **[Test Cases](./TEST_CASES.md)**
- **[Use Cases](./USE_CASES.md)**, **[Use Case Document](./USE_CASE_DOCUMENT.md)**, **[Project Report](./PROJECT_REPORT.md)**, **[Presentation Outline](./PROJECT_PRESENTATION_OUTLINE.md)**
