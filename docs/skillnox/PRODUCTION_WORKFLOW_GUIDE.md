# Production Workflow Guide: Windows PM2 Cluster, Docker Redis & CI/CD

This document explains the live production architecture and day-to-day workflow for **Skillnox** (`skillnox-prod`, `C:\Users\Admin\Documents\skillnox`). See [ARCHITECTURE_CURRENT.md](./ARCHITECTURE_CURRENT.md) for verified module and schema details.

---

## 1. System Architecture & Traffic Flow

The live host runs Skillnox behind Cloudflare Tunnel / local port `3000` with a 4-instance PM2 cluster backed by PostgreSQL 18 (`kitaghire`) and dedicated Docker Redis (`skillnox-redis` on `:6381`):

```
[User Browser] (HTTPS / kitaghire.in)
      │
      ▼
┌──────────────┐
│  PM2 Cluster │  (skillnox-prod · 4 workers on PORT 3000 · cluster mode)
└──────┬───────┘
       ├──► PostgreSQL 18 (127.0.0.1:5432 · kitaghire · max <= 20 conns/worker)
       ├──► Docker Redis  (127.0.0.1:6381 · skillnox-redis · Sessions & Socket.IO)
       └──► Cloud Pools   (NVIDIA NIM Vision + Groq Whisper + Brevo API v3)
```

---

## 2. Component Setup & Configuration

### A. PM2 Process Manager & Clustering
Node.js runs 4 parallel cluster instances managed by PM2 on `PORT=3000`:

*   **Ecosystem Configuration**: `ecosystem.config.cjs`
*   **Startup Command**:
    ```powershell
    cd C:\Users\Admin\Documents\skillnox
    pm2 start ecosystem.config.cjs
    ```
*   **Process Management Commands**:
    - Check running instances: `pm2 status`
    - View live logs: `pm2 logs skillnox-prod`
    - Restart instances with zero-downtime: `pm2 reload skillnox-prod --update-env`

### B. Dedicated Redis Container (`skillnox-redis`)
- Container `skillnox-redis` (`redis:7-alpine`) exposes `127.0.0.1:6381->6379/tcp` with `512mb` `volatile-lru` limit (`docker-compose.yml`).
- Used for Express Redis sessions, Socket.IO cross-worker leaderboard adapter, Redis draft persistence, and cache Pub/Sub invalidation.

### C. Isolated Service Watchdogs
- Ensure any external host watchdogs (such as `ExamCell Watchdog`) target only their own PM2 process (`pm2 restart <name>`) and never invoke global `taskkill /IM node.exe` or `pm2 kill`.

### D. CI/CD Pipeline (GitHub Actions)
The CI/CD pipeline automates testing and deployment. It consists of two stages:

1.  **Continuous Integration (CI)**: Configured in `.github/workflows/ci.yml`. It triggers on every commit, installs packages, checks types (`npm run check`), builds assets, and runs tests.
2.  **Continuous Deployment (CD)**: Configured in `.github/workflows/cd.yml`. It runs on commits to `main` and executes on the self-hosted runner on the Windows host.

---

## 3. How to Set Up the GitHub Self-Hosted Runner

To link your Windows Server to the CD pipeline, you must install the GitHub Runner agent on the server:

1.  Log in to GitHub and navigate to your repository.
2.  Go to **Settings** -> **Actions** -> **Runners** -> Click **New self-hosted runner**.
3.  Select **Windows** as the OS.
4.  Open an **Administrator PowerShell** window on your Windows Server and copy-paste the commands from the GitHub screen:
    - Download and extract the runner package.
    - Run the config script (e.g. `./config.cmd --url https://github.com/... --token ...`).
5.  During configuration, choose the default names and register the runner as a **Windows Service** (highly recommended so it starts automatically with the OS).
6.  To install it as a Windows service manually:
    ```powershell
    ./externals/node/bin/node.exe ./bin/RunnerService.js install
    Start-Service "ActionsRunner"
    ```

---

## 4. Day-to-Day Developer Workflow

When working on features or bug fixes, follow this workflow:

```mermaid
sequenceDiagram
    participant Dev as Developer Laptop
    participant GH as GitHub (CI)
    participant Runner as Server Runner (CD)
    participant App as Live PM2 App

    Dev->>GH: Push feature branch / Open PR
    Note over GH: Triggers CI Workflow
    GH->>GH: Run checks, build, & tests
    Note over GH: PR approved & merged to main branch
    GH->>Runner: Trigger CD Workflow
    Note over Runner: Runs deployment/deploy.ps1
    Runner->>Runner: Pulls latest code
    Runner->>Runner: Installs & compiles assets
    Runner->>Runner: Runs DB push (migrations)
    Runner->>App: pm2 reload (Sequentially restarts workers)
    Note over App: Zero-Downtime deployment complete!
```

1.  **Develop Locally**: Write code and test locally on your laptop.
2.  **Create a Pull Request**: Push changes to GitHub. The CI workflow automatically runs tests to confirm stability.
3.  **Merge to `main`**: Once merged, the CD workflow automatically communicates with the self-hosted runner on the server.
4.  **Automated Server Deployment**: The runner runs `deployment/deploy.ps1` locally on the server:
    - Git pulls the new code.
    - Compiles frontend assets into `client/dist`.
    - Pushes database schema changes (`drizzle-kit push`).
    - Sequentially reloads the PM2 app cluster nodes (no downtime for active users).
    - Reloads Nginx.

---

## 5. Maintenance and Logging Reference

If you encounter issues, connect to the Windows Server and check these files:

| Log Type | Location / Commands | Purpose |
| :--- | :--- | :--- |
| **Application Logs** | `pm2 logs skillnox-prod` | Check for database or JavaScript errors in the API. |
| **Nginx Access/Error Logs** | `C:\nginx\logs\access.log` / `error.log` | Trace incoming requests and proxy errors. |
| **Tunnel Logs** | Event Viewer -> Application Logs (filter for `cloudflared`) | Troubleshoot tunnel connections to Cloudflare. |
| **Deployment Logs** | Repository Actions Tab on GitHub | Review output of the `deploy.ps1` script runs. |
