# Website Watcher — Technical Architecture & Implementation Report

> **Document Type:** Architecture RFC / Implementation Guide  
> **Version:** 1.0.0  
> **Date:** 2026-06-18  
> **Author:** Principal Engineer Review  
> **Status:** APPROVED FOR IMPLEMENTATION

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Architecture](#2-system-architecture)
3. [Folder Structure](#3-folder-structure)
4. [Backend Design](#4-backend-design)
5. [Database Design](#5-database-design)
6. [Entity Relationship Diagram](#6-entity-relationship-diagram)
7. [API Design](#7-api-design)
8. [Authentication](#8-authentication)
9. [Worker Service](#9-worker-service)
10. [Scheduler](#10-scheduler)
11. [Playwright Runner](#11-playwright-runner)
12. [Supported Checks](#12-supported-checks)
13. [Screenshot Storage](#13-screenshot-storage)
14. [AI Failure Explanation Layer](#14-ai-failure-explanation-layer)
15. [Sequence Diagrams](#15-sequence-diagrams)
16. [Docker Architecture](#16-docker-architecture)
17. [Azure Deployment Architecture](#17-azure-deployment-architecture)
18. [CI/CD](#18-cicd)
19. [Monitoring and Logging](#19-monitoring-and-logging)
20. [Security](#20-security)
21. [MVP Roadmap](#21-mvp-roadmap)
22. [Future Improvements](#22-future-improvements)
23. [Tradeoffs and Design Decisions](#23-tradeoffs-and-design-decisions)

---

## 1. Executive Summary

### What Is Website Watcher?

Website Watcher is a **scheduled browser monitoring system** that uses real Playwright-driven browsers to periodically visit websites, execute configurable checks, capture screenshots, and surface failures with plain-English AI explanations.

It occupies the gap between dumb HTTP ping monitors (UptimeRobot) and full browser automation platforms (Selenium Grid, Sauce Labs). It is designed to be owned and operated by a single developer.

### Core Use Cases

- **Uptime monitoring with visual proof** — know not just that a site is down but *what it looks like* when it fails.
- **Element presence checks** — confirm a critical CTA button, login form, or product listing still exists after a deploy.
- **Status code validation** — catch silent 4xx/5xx responses that browsers swallow.
- **Screenshot archiving** — maintain a time-series visual record of any webpage.
- **Human-readable failure reports** — LLM-generated explanations tell non-engineers what went wrong without reading stack traces.

### Target Users

- **Solo developers** maintaining client sites or side projects.
- **Small agencies** needing lightweight post-deploy smoke testing.
- **QA engineers** wanting a cheap, self-hosted Playwright smoke suite with scheduling.

### Scope of MVP

| In Scope | Out of Scope |
|---|---|
| User registration & auth | Team accounts / RBAC |
| Add/edit/delete websites | Visual regression diffing |
| Configurable check intervals | Multi-step user journeys |
| Page load, element, status checks | Network throttling / device emulation |
| Screenshot capture & storage | Video recording |
| Run history & logs | Slack / email notifications (Phase 3) |
| AI failure explanations (Phase 3) | Self-healing selectors |
| Docker Compose local dev | Kubernetes / Helm |
| Azure Container Apps deploy | Multi-region |
| GitHub Actions CI/CD | Blue/green deployments |

### Scope Exclusions (Deliberate)

This is **not** a QA automation platform. It does not generate tests, repair broken selectors, or simulate user behavior beyond what a single configurable check per website requires. Every excluded feature represents a scope trap that would convert a 2-week project into a 6-month one.

---

## 2. System Architecture

### High-Level Component Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                          USER / BROWSER                             │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ HTTPS
┌──────────────────────────────▼──────────────────────────────────────┐
│                     React Frontend (Vite + TS)                      │
│   Dashboard │ Website List │ Run History │ Screenshot Viewer        │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ REST / JSON
┌──────────────────────────────▼──────────────────────────────────────┐
│                       FastAPI Backend (Python)                      │
│   Auth │ Websites │ Checks │ Runs │ Screenshots │ Notifications     │
└────────┬──────────────────────────────────┬───────────────────────--┘
         │ SQLAlchemy (async)               │ Enqueue jobs
┌────────▼────────────┐          ┌──────────▼──────────────────────-─┐
│   PostgreSQL DB     │          │         Redis (RQ Queue)           │
│  users, websites,   │          │  "default" queue                   │
│  checks, runs,      │          │  job payloads                      │
│  screenshots        │          └──────────┬──────────────────────--─┘
└─────────────────────┘                     │ Dequeue
                               ┌────────────▼───────────────────────-┐
                               │        RQ Worker Service             │
                               │   APScheduler (interval enqueue)    │
                               └────────────┬───────────────────────-┘
                                            │ Launches
                               ┌────────────▼───────────────────────-┐
                               │       Playwright Runner              │
                               │  browser → navigate → checks         │
                               │  → screenshot → results              │
                               └────────────┬───────────────────────-┘
                                            │ Writes
                         ┌──────────────────┼──────────────────────-─┐
                         │                  │                         │
              ┌──────────▼──────┐  ┌────────▼────────┐  ┌───────────▼──────┐
              │  PostgreSQL     │  │  Azure Blob /   │  │  LangChain LLM   │
              │  run results    │  │  Local FS        │  │  (failures only) │
              └─────────────────┘  │  screenshots    │  └──────────────────┘
                                   └─────────────────┘
```

### Component Responsibilities

| Component | Technology | Responsibility |
|---|---|---|
| **Frontend** | React + Vite + Tailwind + TS | User interface, API consumption |
| **Backend API** | FastAPI + Python 3.11+ | REST API, business logic, auth |
| **Database** | PostgreSQL 15 | Persistent state, all domain data |
| **Message Queue** | Redis 7 | Job queue backing store |
| **Worker** | RQ (Python) | Executes browser check jobs |
| **Scheduler** | APScheduler (inside Worker) | Enqueues periodic jobs |
| **Browser Runner** | Playwright (async) | Real browser execution |
| **Screenshot Store** | Azure Blob Storage | Binary screenshot persistence |
| **AI Layer** | LangChain + OpenAI/Anthropic | Failure explanation (on-demand) |

---

## 3. Folder Structure

```
website-watcher/                        # Monorepo root
│
├── frontend/                           # React + Vite application
│   ├── public/                         # Static assets
│   ├── src/
│   │   ├── api/                        # Typed API client (axios/fetch wrappers)
│   │   │   ├── client.ts               # Base axios instance, interceptors
│   │   │   ├── websites.ts             # Website CRUD calls
│   │   │   ├── runs.ts                 # Run history calls
│   │   │   └── auth.ts                 # Auth endpoints
│   │   ├── components/
│   │   │   ├── ui/                     # Shadcn/radix primitives
│   │   │   ├── layout/                 # Shell, nav, sidebar
│   │   │   ├── websites/               # WebsiteCard, WebsiteForm
│   │   │   ├── runs/                   # RunTable, RunDetail
│   │   │   └── screenshots/            # ScreenshotViewer
│   │   ├── hooks/                      # useWebsites, useRuns, useAuth
│   │   ├── pages/                      # Route-level components
│   │   │   ├── Dashboard.tsx
│   │   │   ├── WebsiteDetail.tsx
│   │   │   ├── RunDetail.tsx
│   │   │   └── Login.tsx
│   │   ├── stores/                     # Zustand stores (auth, ui)
│   │   ├── types/                      # Shared TypeScript types
│   │   ├── utils/                      # Formatters, helpers
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.ts
│   ├── tsconfig.json
│   └── vite.config.ts
│
├── backend/                            # FastAPI application
│   ├── app/
│   │   ├── api/
│   │   │   ├── v1/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── router.py           # Aggregate all v1 routers
│   │   │   │   ├── auth.py             # /auth/register, /auth/login, /auth/me
│   │   │   │   ├── websites.py         # /websites CRUD
│   │   │   │   ├── checks.py           # /websites/{id}/checks
│   │   │   │   ├── runs.py             # /websites/{id}/runs
│   │   │   │   └── screenshots.py      # /runs/{id}/screenshots
│   │   │   └── deps.py                 # get_db, get_current_user
│   │   ├── core/
│   │   │   ├── config.py               # Settings (pydantic-settings)
│   │   │   ├── security.py             # JWT encode/decode, password hash
│   │   │   ├── logging.py              # Structlog setup
│   │   │   └── exceptions.py           # Custom exception classes
│   │   ├── db/
│   │   │   ├── base.py                 # SQLAlchemy declarative base
│   │   │   ├── session.py              # Async session factory
│   │   │   └── migrations/             # Alembic migration scripts
│   │   │       ├── env.py
│   │   │       ├── script.py.mako
│   │   │       └── versions/
│   │   ├── models/                     # SQLAlchemy ORM models
│   │   │   ├── user.py
│   │   │   ├── website.py
│   │   │   ├── check.py
│   │   │   ├── run.py
│   │   │   ├── screenshot.py
│   │   │   └── notification.py
│   │   ├── schemas/                    # Pydantic request/response schemas (DTOs)
│   │   │   ├── user.py
│   │   │   ├── website.py
│   │   │   ├── check.py
│   │   │   ├── run.py
│   │   │   └── screenshot.py
│   │   ├── services/                   # Business logic layer
│   │   │   ├── user_service.py
│   │   │   ├── website_service.py
│   │   │   ├── run_service.py
│   │   │   └── job_service.py          # Enqueues RQ jobs
│   │   ├── repositories/               # Database access layer
│   │   │   ├── base_repo.py
│   │   │   ├── user_repo.py
│   │   │   ├── website_repo.py
│   │   │   └── run_repo.py
│   │   ├── middleware/
│   │   │   ├── request_id.py
│   │   │   └── cors.py
│   │   └── main.py                     # FastAPI app factory
│   ├── tests/
│   │   ├── conftest.py
│   │   ├── test_auth.py
│   │   ├── test_websites.py
│   │   └── test_runs.py
│   ├── alembic.ini
│   ├── .env.example
│   ├── pyproject.toml
│   └── Dockerfile
│
├── worker/                             # RQ Worker + Playwright runner
│   ├── app/
│   │   ├── core/
│   │   │   ├── config.py               # Worker-specific settings
│   │   │   └── logging.py
│   │   ├── runner/
│   │   │   ├── playwright_runner.py    # Main Playwright execution logic
│   │   │   ├── checks/
│   │   │   │   ├── base_check.py       # Abstract base check
│   │   │   │   ├── page_load.py        # Page load timing check
│   │   │   │   ├── element_exists.py   # CSS selector check
│   │   │   │   ├── status_code.py      # HTTP status check
│   │   │   │   └── screenshot.py       # Screenshot capture
│   │   │   └── result_builder.py       # Assemble CheckResult objects
│   │   ├── storage/
│   │   │   └── blob_storage.py         # Azure Blob / local FS adapter
│   │   ├── ai/
│   │   │   └── explainer.py            # LangChain failure explanation
│   │   ├── scheduler/
│   │   │   └── scheduler.py            # APScheduler setup, job enqueue loop
│   │   ├── tasks/
│   │   │   └── run_checks.py           # RQ task entry point
│   │   └── db/
│   │       └── session.py              # Shared DB session for worker
│   ├── tests/
│   │   ├── test_runner.py
│   │   └── test_checks.py
│   ├── .env.example
│   ├── pyproject.toml
│   └── Dockerfile
│
├── shared/                             # Code shared between backend + worker
│   ├── models/                         # Shared Pydantic models (not ORM)
│   │   └── check_result.py
│   └── constants.py                    # Enums: CheckStatus, RunStatus
│
├── docker/
│   ├── docker-compose.yml              # Full local dev stack
│   ├── docker-compose.prod.yml         # Production overrides
│   └── nginx/
│       └── nginx.conf                  # (Optional) reverse proxy config
│
├── .github/
│   └── workflows/
│       ├── ci.yml                      # Lint, test on PR
│       └── deploy.yml                  # Build, push, deploy on main merge
│
├── docs/
│   ├── TECHNICAL_REPORT.md             # This document
│   ├── api-reference.md
│   └── runbook.md
│
├── scripts/
│   ├── seed.py                         # Dev database seeder
│   ├── migrate.sh                      # Alembic migration runner
│   └── local_dev.sh                    # Start services helper
│
├── .env.example                        # Root-level env template
├── .gitignore
├── README.md
└── pyproject.toml                      # Root linting config (ruff, mypy)
```

### Folder Purpose Summary

| Folder | Purpose |
|---|---|
| `frontend/` | Vite React SPA — all UI code lives here |
| `backend/` | FastAPI service — HTTP API, auth, business logic |
| `worker/` | RQ worker — job execution, Playwright, AI, scheduler |
| `shared/` | Python models shared between backend and worker without circular imports |
| `docker/` | Compose files and any reverse proxy config |
| `.github/` | GitHub Actions CI/CD pipelines |
| `docs/` | Architecture docs, runbooks |
| `scripts/` | One-off dev/ops helper scripts |

---

## 4. Backend Design

### FastAPI Project Structure Principles

The backend follows a layered architecture:

```
HTTP Request
    │
    ▼
Router (api/v1/*.py)          ← Input validation via Pydantic schemas
    │
    ▼
Service Layer (services/)     ← Business logic, orchestration
    │
    ▼
Repository Layer (repos/)     ← DB queries only, no business logic
    │
    ▼
SQLAlchemy Models (models/)   ← ORM table definitions
    │
    ▼
PostgreSQL
```

### Layer Responsibilities

**Router / Controller (`api/v1/`)**
- Receives HTTP requests
- Validates input with Pydantic schemas (`schemas/`)
- Calls the appropriate service
- Returns Pydantic response schemas
- Handles HTTP-level concerns: status codes, headers
- Never touches the database directly

**Service Layer (`services/`)**
- Implements all business logic
- Orchestrates multiple repository calls
- Handles transactions
- Raises domain exceptions (not HTTP exceptions)
- Calls `job_service.py` to enqueue RQ jobs

**Repository Layer (`repositories/`)**
- One class per model
- Pure database operations: select, insert, update, delete
- Returns ORM objects or None — no business logic
- All queries are async (AsyncSession)

**Models (`models/`)**
- SQLAlchemy ORM class definitions
- No methods beyond `__repr__`
- Map 1:1 to database tables

**Schemas (`schemas/`)**
- Pydantic models for request validation and response serialization
- Named with suffix: `WebsiteCreate`, `WebsiteRead`, `WebsiteUpdate`
- Response schemas use `model_config = ConfigDict(from_attributes=True)`

### Configuration (`core/config.py`)

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # App
    APP_ENV: str = "development"
    SECRET_KEY: str
    DEBUG: bool = False

    # Database
    DATABASE_URL: str  # postgresql+asyncpg://...

    # Redis
    REDIS_URL: str = "redis://localhost:6379/0"

    # Storage
    STORAGE_BACKEND: str = "local"  # "azure" | "local"
    AZURE_STORAGE_CONNECTION_STRING: str = ""
    AZURE_BLOB_CONTAINER: str = "screenshots"
    LOCAL_STORAGE_PATH: str = "/data/screenshots"

    # AI
    OPENAI_API_KEY: str = ""
    AI_ENABLED: bool = False

    # JWT
    JWT_ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 60 * 24 * 7  # 7 days

    class Config:
        env_file = ".env"

settings = Settings()
```

### Dependency Injection (`api/deps.py`)

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.ext.asyncio import AsyncSession
from app.db.session import async_session_factory
from app.core.security import decode_access_token
from app.repositories.user_repo import UserRepository

bearer_scheme = HTTPBearer()

async def get_db() -> AsyncSession:
    async with async_session_factory() as session:
        yield session

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(bearer_scheme),
    db: AsyncSession = Depends(get_db),
):
    token = credentials.credentials
    user_id = decode_access_token(token)
    if not user_id:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED)
    user = await UserRepository(db).get_by_id(user_id)
    if not user:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED)
    return user
```

### Exception Handling

```python
# core/exceptions.py
class NotFoundError(Exception):
    pass

class ForbiddenError(Exception):
    pass

class ConflictError(Exception):
    pass

# main.py — register exception handlers
@app.exception_handler(NotFoundError)
async def not_found_handler(request, exc):
    return JSONResponse(status_code=404, content={"detail": str(exc)})
```

### Middleware

- **CORS**: Allow frontend origin in dev, restrict in prod
- **Request ID**: Inject `X-Request-ID` header, attach to structlog context
- **Request Logging**: Log method, path, status code, duration

### Logging (`core/logging.py`)

```python
import structlog

structlog.configure(
    processors=[
        structlog.contextvars.merge_contextvars,
        structlog.processors.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer(),
    ]
)

log = structlog.get_logger()
```

---

## 5. Database Design

### SQL Schema

```sql
-- ============================================================
-- EXTENSIONS
-- ============================================================
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ============================================================
-- ENUMS
-- ============================================================
CREATE TYPE run_status AS ENUM ('pending', 'running', 'success', 'failed', 'timeout', 'error');
CREATE TYPE check_type AS ENUM ('page_load', 'element_exists', 'status_code', 'screenshot');
CREATE TYPE check_status AS ENUM ('pass', 'fail', 'error', 'skipped');
CREATE TYPE notification_channel AS ENUM ('email', 'webhook');

-- ============================================================
-- USERS
-- ============================================================
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email       VARCHAR(255) NOT NULL UNIQUE,
    -- Bcrypt hash of password. NULL if using OAuth provider.
    password_hash VARCHAR(255),
    full_name   VARCHAR(255),
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);

-- ============================================================
-- WEBSITES
-- ============================================================
CREATE TABLE websites (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    url             TEXT NOT NULL,
    -- Check interval in minutes. Minimum 1, default 60.
    interval_minutes INTEGER NOT NULL DEFAULT 60 CHECK (interval_minutes >= 1),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    -- UTC timestamp of when the next check should run.
    next_run_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    -- UTC timestamp of the most recently completed run.
    last_run_at     TIMESTAMPTZ,
    -- Denormalized status from the most recent run for fast dashboard queries.
    last_run_status run_status,
    -- Playwright timeout in milliseconds for page navigation.
    timeout_ms      INTEGER NOT NULL DEFAULT 30000,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_websites_user_id ON websites(user_id);
-- Used by the scheduler to find websites due for a check.
CREATE INDEX idx_websites_next_run ON websites(next_run_at) WHERE is_active = TRUE;

-- ============================================================
-- CHECKS
-- ============================================================
-- Each website can have multiple checks. A run executes all checks for a website.
CREATE TABLE checks (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    website_id  UUID NOT NULL REFERENCES websites(id) ON DELETE CASCADE,
    check_type  check_type NOT NULL,
    -- JSON config specific to the check type.
    -- page_load:      {"max_load_ms": 3000}
    -- element_exists: {"selector": "#login-btn", "timeout_ms": 5000}
    -- status_code:    {"expected_status": 200}
    -- screenshot:     {} (no config required)
    config      JSONB NOT NULL DEFAULT '{}',
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    -- Display order within a website's check list.
    sort_order  INTEGER NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_checks_website_id ON checks(website_id);

-- ============================================================
-- RUNS
-- ============================================================
-- One run per website per scheduled execution.
CREATE TABLE runs (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    website_id      UUID NOT NULL REFERENCES websites(id) ON DELETE CASCADE,
    status          run_status NOT NULL DEFAULT 'pending',
    -- ISO timestamp when the job was enqueued.
    started_at      TIMESTAMPTZ,
    -- ISO timestamp when all checks completed (success or failure).
    completed_at    TIMESTAMPTZ,
    -- Duration of the full run in milliseconds.
    duration_ms     INTEGER,
    -- Final URL after redirects (may differ from website.url).
    final_url       TEXT,
    -- HTTP status code returned by the page.
    http_status     INTEGER,
    -- Raw Playwright console errors and exceptions, stored as JSON array.
    console_errors  JSONB DEFAULT '[]',
    -- AI-generated plain English explanation of failure. NULL if pass or AI disabled.
    ai_explanation  TEXT,
    -- RQ job ID for deduplication and debugging.
    job_id          VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_runs_website_id ON runs(website_id);
CREATE INDEX idx_runs_status ON runs(status);
-- Used to fetch recent run history.
CREATE INDEX idx_runs_created_at ON runs(created_at DESC);

-- ============================================================
-- CHECK RESULTS
-- ============================================================
-- Granular per-check results for each run.
CREATE TABLE check_results (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    run_id      UUID NOT NULL REFERENCES runs(id) ON DELETE CASCADE,
    check_id    UUID NOT NULL REFERENCES checks(id) ON DELETE CASCADE,
    status      check_status NOT NULL,
    -- Human-readable message: "Element '#login-btn' found" or error detail.
    message     TEXT,
    -- Actual value observed (e.g. "200", "3241ms", "element not found").
    actual_value TEXT,
    -- Expected value from check config (e.g. "200", "<3000ms").
    expected_value TEXT,
    -- Duration this specific check took in ms.
    duration_ms INTEGER,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_check_results_run_id ON check_results(run_id);

-- ============================================================
-- SCREENSHOTS
-- ============================================================
CREATE TABLE screenshots (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    run_id          UUID NOT NULL REFERENCES runs(id) ON DELETE CASCADE,
    -- Blob storage key / path. Relative to container root.
    storage_key     TEXT NOT NULL UNIQUE,
    -- Publicly accessible URL (signed URL or CDN URL).
    public_url      TEXT,
    -- File size in bytes.
    file_size_bytes INTEGER,
    -- "full_page" | "viewport"
    capture_type    VARCHAR(50) NOT NULL DEFAULT 'full_page',
    -- Pixel dimensions.
    width_px        INTEGER,
    height_px       INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_screenshots_run_id ON screenshots(run_id);

-- ============================================================
-- NOTIFICATIONS
-- ============================================================
CREATE TABLE notifications (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    website_id  UUID NOT NULL REFERENCES websites(id) ON DELETE CASCADE,
    channel     notification_channel NOT NULL,
    -- Channel-specific config: {"email": "user@example.com"} or {"url": "https://..."}
    config      JSONB NOT NULL DEFAULT '{}',
    -- Only notify on consecutive failures exceeding this threshold.
    failure_threshold INTEGER NOT NULL DEFAULT 1,
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_notifications_website_id ON notifications(website_id);

-- ============================================================
-- AUDIT TRIGGER (updated_at auto-maintenance)
-- ============================================================
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated_at BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
CREATE TRIGGER trg_websites_updated_at BEFORE UPDATE ON websites
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
CREATE TRIGGER trg_checks_updated_at BEFORE UPDATE ON checks
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
CREATE TRIGGER trg_runs_updated_at BEFORE UPDATE ON runs
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
CREATE TRIGGER trg_notifications_updated_at BEFORE UPDATE ON notifications
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

---

## 6. Entity Relationship Diagram

```
┌──────────────────┐
│      users       │
├──────────────────┤
│ id (PK)          │
│ email            │
│ password_hash    │
│ full_name        │
│ is_active        │
│ created_at       │
│ updated_at       │
└────────┬─────────┘
         │ 1
         │ owns
         │ *
┌────────▼─────────┐          ┌──────────────────────┐
│    websites      │          │    notifications      │
├──────────────────┤          ├──────────────────────┤
│ id (PK)          │◄─────────│ id (PK)              │
│ user_id (FK)     │ 1      * │ website_id (FK)       │
│ name             │          │ channel               │
│ url              │          │ config                │
│ interval_minutes │          │ failure_threshold     │
│ is_active        │          │ is_active             │
│ next_run_at      │          └──────────────────────┘
│ last_run_at      │
│ last_run_status  │
│ timeout_ms       │
└──┬───────────────┘
   │ 1                  │ 1
   │ has                │ has
   │ *                  │ *
┌──▼───────────┐   ┌────▼──────────┐
│    checks    │   │     runs      │
├──────────────┤   ├───────────────┤
│ id (PK)      │   │ id (PK)       │
│ website_id   │   │ website_id    │
│ check_type   │   │ status        │
│ config       │   │ started_at    │
│ is_active    │   │ completed_at  │
│ sort_order   │   │ duration_ms   │
└──────┬───────┘   │ final_url     │
       │           │ http_status   │
       │           │ console_errors│
       │           │ ai_explanation│
       │           │ job_id        │
       │           └───┬───────────┘
       │               │ 1
       │               │ has
       │               │ *
       │      ┌────────▼──────────┐     ┌──────────────────┐
       │      │   check_results   │     │   screenshots     │
       │      ├───────────────────┤     ├──────────────────┤
       └─────►│ id (PK)           │     │ id (PK)          │
        *     │ run_id (FK)       │     │ run_id (FK)      │
              │ check_id (FK)     │     │ storage_key      │
              │ status            │     │ public_url       │
              │ message           │     │ file_size_bytes  │
              │ actual_value      │     │ capture_type     │
              │ expected_value    │     │ width_px         │
              │ duration_ms       │     │ height_px        │
              └───────────────────┘     └──────────────────┘
```

---

## 7. API Design

### Base URL
```
https://api.websitewatcher.io/api/v1
```

### Authentication Endpoints

#### `POST /auth/register`
```json
// Request
{
  "email": "user@example.com",
  "password": "securepassword123",
  "full_name": "Jane Smith"
}

// Response 201
{
  "id": "uuid",
  "email": "user@example.com",
  "full_name": "Jane Smith",
  "created_at": "2026-06-18T12:00:00Z"
}
```

#### `POST /auth/login`
```json
// Request
{
  "email": "user@example.com",
  "password": "securepassword123"
}

// Response 200
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer",
  "expires_in": 604800
}
```

#### `GET /auth/me`
```
// Headers: Authorization: Bearer <token>

// Response 200
{
  "id": "uuid",
  "email": "user@example.com",
  "full_name": "Jane Smith"
}
```

### Website Endpoints

#### `GET /websites`
```json
// Response 200
{
  "items": [
    {
      "id": "uuid",
      "name": "My Shop",
      "url": "https://myshop.com",
      "interval_minutes": 60,
      "is_active": true,
      "last_run_at": "2026-06-18T11:00:00Z",
      "last_run_status": "success",
      "next_run_at": "2026-06-18T12:00:00Z"
    }
  ],
  "total": 1
}
```

#### `POST /websites`
```json
// Request
{
  "name": "My Shop",
  "url": "https://myshop.com",
  "interval_minutes": 30,
  "timeout_ms": 15000
}

// Response 201 — full website object
```

#### `GET /websites/{id}` — `PATCH /websites/{id}` — `DELETE /websites/{id}`

Standard CRUD. PATCH accepts partial updates. DELETE is soft-delete (sets `is_active = false`). Hard delete is a separate admin-only operation.

#### `POST /websites/{id}/trigger`
```json
// Immediately enqueue a run regardless of schedule
// Response 202
{
  "run_id": "uuid",
  "message": "Run enqueued"
}
```

### Check Endpoints

#### `GET /websites/{id}/checks`
```json
// Response 200
{
  "items": [
    {
      "id": "uuid",
      "check_type": "element_exists",
      "config": {"selector": "#add-to-cart"},
      "is_active": true
    }
  ]
}
```

#### `POST /websites/{id}/checks`
```json
// Request — page_load check
{
  "check_type": "page_load",
  "config": {"max_load_ms": 3000}
}

// Request — element_exists check
{
  "check_type": "element_exists",
  "config": {"selector": "#checkout-btn", "timeout_ms": 5000}
}

// Request — status_code check
{
  "check_type": "status_code",
  "config": {"expected_status": 200}
}
```

### Run Endpoints

#### `GET /websites/{id}/runs`
```json
// Query params: ?limit=20&offset=0&status=failed
// Response 200
{
  "items": [
    {
      "id": "uuid",
      "status": "failed",
      "started_at": "2026-06-18T11:00:00Z",
      "completed_at": "2026-06-18T11:00:12Z",
      "duration_ms": 12340,
      "http_status": 200,
      "ai_explanation": "The login button was not found on the page...",
      "check_results": [
        {
          "check_type": "element_exists",
          "status": "fail",
          "message": "Element '#login-btn' not found within 5000ms",
          "actual_value": "not found",
          "expected_value": "found"
        }
      ]
    }
  ],
  "total": 47
}
```

#### `GET /runs/{id}` — Full run detail including check results and screenshot URLs

### Screenshot Endpoints

#### `GET /runs/{id}/screenshots`
```json
// Response 200
{
  "items": [
    {
      "id": "uuid",
      "public_url": "https://watcher.blob.core.windows.net/...",
      "capture_type": "full_page",
      "width_px": 1280,
      "height_px": 5240,
      "file_size_bytes": 184320,
      "created_at": "2026-06-18T11:00:08Z"
    }
  ]
}
```

### Status Codes Reference

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted (async job enqueued) |
| 204 | No Content (delete) |
| 400 | Bad Request — validation error |
| 401 | Unauthorized — missing/invalid token |
| 403 | Forbidden — resource belongs to another user |
| 404 | Not Found |
| 409 | Conflict — e.g. duplicate email |
| 422 | Unprocessable Entity — Pydantic validation |
| 429 | Rate Limited |
| 500 | Internal Server Error |

---

## 8. Authentication

### Decision: Self-Hosted JWT

**Recommendation: Custom JWT with bcrypt passwords** stored in PostgreSQL.

#### Comparison

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **JWT (self-hosted)** | No external dependency, full control, zero cost, runs offline | You own security | ✅ **Chosen** |
| Supabase Auth | Managed, fast to set up | Ties you to Supabase hosting, harder to migrate | Skip unless using Supabase DB |
| Clerk | Beautiful DX, social login | $0.02/MAU, external dependency, overkill | Skip for MVP |
| Auth0 | Mature, battle-tested | $0.023/MAU, complex config, vendor lock | Skip for MVP |

**Why JWT wins for this project:** There are no team accounts, no SSO requirements, and no social login in the MVP. Bcrypt + UUID + JWT in ~100 lines of Python is well-understood, zero-cost, and entirely self-contained.

### Implementation

```python
# core/security.py
from datetime import datetime, timedelta, timezone
import jwt
import bcrypt
from app.core.config import settings

def hash_password(plain: str) -> str:
    return bcrypt.hashpw(plain.encode(), bcrypt.gensalt()).decode()

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode(), hashed.encode())

def create_access_token(user_id: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(
        minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES
    )
    return jwt.encode(
        {"sub": user_id, "exp": expire},
        settings.SECRET_KEY,
        algorithm=settings.JWT_ALGORITHM,
    )

def decode_access_token(token: str) -> str | None:
    try:
        payload = jwt.decode(
            token, settings.SECRET_KEY, algorithms=[settings.JWT_ALGORITHM]
        )
        return payload.get("sub")
    except jwt.PyJWTError:
        return None
```

### User Flow

1. `POST /auth/register` → hash password, insert user, return user object
2. `POST /auth/login` → verify password, issue JWT (7-day expiry)
3. All protected endpoints → `Authorization: Bearer <token>` header
4. `get_current_user` dep decodes token, fetches user, injects into handler
5. No refresh token in MVP (7-day token is acceptable for a monitoring tool)

---

## 9. Worker Service

### Technology Decision: RQ + Redis

**Recommendation: RQ (Redis Queue)**

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **RQ** | Minimal setup, Pythonic, easy to debug, excellent Redis integration | No priority queues, no complex routing | ✅ **Chosen** |
| Celery | Mature, feature-rich, battle-tested | Complex config, multiple brokers supported = more foot guns | Overkill |
| APScheduler | No broker needed, pure Python | Not a queue; jobs run in-process, hard to scale out | Use for *scheduling* only, not execution |

**Decision:** Use APScheduler to *trigger* enqueues (scheduling layer), and RQ to *execute* jobs (worker layer). This separation of concerns is clean and each tool does one thing well.

### Worker Architecture

```
APScheduler (runs inside worker process)
    │
    │ Every 30 seconds: query DB for websites due for a run
    │
    ▼
RQ Queue ("default")
    │
    │ Worker process dequeues job
    │
    ▼
run_checks(website_id)         ← RQ task
    │
    ├── Mark run as "running" in DB
    ├── Launch Playwright
    ├── Execute all active checks
    ├── Capture screenshot
    ├── Upload screenshot to blob storage
    ├── Record check results in DB
    ├── Mark run as "success" or "failed"
    ├── (If failed) call AI explainer
    └── Update website.next_run_at
```

### Job Lifecycle

```
ENQUEUED → STARTED → (check execution) → SUCCESS
                   ↘                   ↘
                    TIMEOUT              FAILED
                                       ↘
                                        AI_EXPLAIN → UPDATE DB
```

### RQ Worker Startup (`worker/app/tasks/run_checks.py`)

```python
from rq import Queue
from redis import Redis
from app.core.config import settings

redis_conn = Redis.from_url(settings.REDIS_URL)
q = Queue("default", connection=redis_conn)

def enqueue_website_run(website_id: str) -> str:
    job = q.enqueue(
        "app.tasks.run_checks.execute_run",
        website_id,
        job_timeout=120,        # 2 minute hard kill
        result_ttl=3600,        # Keep result in Redis 1hr
        failure_ttl=86400,      # Keep failures 24hr
        retry=Retry(max=2, intervals=[10, 30]),
    )
    return job.id
```

### Retry Logic

- Max 2 retries with exponential backoff: 10s, 30s
- After all retries exhausted: run marked as `error`, AI explanation triggered
- Idempotency: `job_id` stored on the run row; duplicate enqueues checked by `job_id`

### Concurrency

- Worker processes: 1–3 (configurable via `WEB_CONCURRENCY` or `RQ_WORKER_COUNT`)
- Each worker handles one job at a time (single-threaded Playwright isolation)
- Multiple workers can run in parallel via Docker Compose `scale`

### State Transitions

```
pending ──► running ──► success
               │
               ├──► failed    (checks failed, site responded)
               ├──► timeout   (Playwright navigation exceeded timeout_ms)
               └──► error     (unhandled exception in worker)
```

---

## 10. Scheduler

### Design

APScheduler runs inside the same worker container. It does **not** execute Playwright jobs — it only enqueues them. This is the critical design decision: keep the scheduler lightweight.

```python
# worker/app/scheduler/scheduler.py
from apscheduler.schedulers.blocking import BlockingScheduler
from apscheduler.triggers.interval import IntervalTrigger
from app.tasks.run_checks import enqueue_due_websites
import logging

scheduler = BlockingScheduler()

@scheduler.scheduled_job(IntervalTrigger(seconds=30))
def poll_and_enqueue():
    """
    Every 30 seconds: query PostgreSQL for websites whose
    next_run_at <= NOW() and is_active = TRUE.
    Enqueue one RQ job per website found.
    """
    enqueue_due_websites()

if __name__ == "__main__":
    logging.basicConfig()
    scheduler.start()
```

### Enqueue Flow

```python
# worker/app/tasks/run_checks.py
from app.db.session import sync_session_factory
from app.repositories.website_repo import WebsiteRepository
from datetime import datetime, timezone

def enqueue_due_websites():
    with sync_session_factory() as db:
        repo = WebsiteRepository(db)
        due_websites = repo.get_due_for_run(limit=50)
        for website in due_websites:
            job_id = enqueue_website_run(str(website.id))
            # Mark as running immediately to prevent double-enqueue
            repo.mark_run_enqueued(website.id, job_id)
            db.commit()
```

### `next_run_at` Lifecycle

1. Website created → `next_run_at = NOW()`
2. Job enqueued → `next_run_at = NOW() + interval_minutes` (set immediately to prevent re-enqueue)
3. Run completes → `last_run_at = NOW()`, `last_run_status = <status>`

This approach means the scheduler never needs to know about individual job status — it simply trusts `next_run_at`.

### Failure Handling

- If a run errors and the worker dies: `next_run_at` was already advanced, so the website will be re-checked at the next interval naturally.
- If a run was enqueued but RQ worker crashed before dequeueing: RQ persists jobs in Redis; they survive worker restarts.

---

## 11. Playwright Runner

### Full Execution Flow

```
execute_run(website_id)
    │
    1. Fetch website + active checks from DB
    2. Create run record (status=running)
    │
    3. async with async_playwright() as p:
    │       browser = await p.chromium.launch(headless=True)
    │       context = await browser.new_context(viewport={"width": 1280, "height": 800})
    │       page = await context.new_page()
    │
    4. Intercept console errors
    │       page.on("console", capture_console_error)
    │
    5. response = await page.goto(url, timeout=timeout_ms, wait_until="networkidle")
    │
    6. For each active check:
    │       result = await check.execute(page, response)
    │       store result in check_results list
    │
    7. screenshot_bytes = await page.screenshot(full_page=True)
    │       upload_to_storage(screenshot_bytes)
    │
    8. await browser.close()
    │
    9. Persist run + check_results + screenshot to DB
   10. Determine overall run status (any fail → failed)
   11. If failed and AI enabled: call explainer
   12. Update website.last_run_at, last_run_status
```

### Python Implementation

```python
# worker/app/runner/playwright_runner.py
import asyncio
from datetime import datetime, timezone
from playwright.async_api import async_playwright, Page, Response
from app.runner.checks.base_check import BaseCheck
from app.runner.result_builder import RunResult
from app.storage.blob_storage import StorageAdapter
from app.ai.explainer import explain_failure
from app.core.config import settings

async def execute_browser_run(
    website_id: str,
    url: str,
    timeout_ms: int,
    checks: list[BaseCheck],
    storage: StorageAdapter,
) -> RunResult:
    console_errors = []
    result = RunResult(website_id=website_id)

    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        context = await browser.new_context(
            viewport={"width": 1280, "height": 800},
            user_agent="WebsiteWatcher/1.0",
        )
        page = await context.new_page()
        page.on("console", lambda msg: console_errors.append(msg.text)
                if msg.type == "error" else None)

        try:
            response: Response = await page.goto(
                url,
                timeout=timeout_ms,
                wait_until="networkidle",
            )
            result.http_status = response.status
            result.final_url = page.url

            # Execute each configured check
            for check in checks:
                check_result = await check.execute(page, response)
                result.check_results.append(check_result)

            # Always capture a screenshot
            screenshot_bytes = await page.screenshot(full_page=True)
            storage_key = await storage.upload(
                screenshot_bytes,
                f"runs/{result.run_id}/{datetime.now(timezone.utc).isoformat()}.png"
            )
            result.screenshot_key = storage_key

        except Exception as exc:
            result.error = str(exc)
            result.status = "error"
        finally:
            await browser.close()

    result.console_errors = console_errors
    result.finalize()  # sets status based on check results
    return result
```

---

## 12. Supported Checks

### MVP Check Catalogue

#### 1. Page Load Check

**Purpose:** Verify the page loads within an acceptable time threshold.

**Config:**
```json
{"max_load_ms": 3000}
```

**Implementation:**
```python
class PageLoadCheck(BaseCheck):
    async def execute(self, page: Page, response: Response) -> CheckResult:
        # Playwright records timing via performance API
        timing = await page.evaluate("""
            () => {
                const t = performance.timing;
                return t.loadEventEnd - t.navigationStart;
            }
        """)
        passed = timing <= self.config["max_load_ms"]
        return CheckResult(
            check_type="page_load",
            status="pass" if passed else "fail",
            actual_value=f"{timing}ms",
            expected_value=f"<={self.config['max_load_ms']}ms",
            message=f"Page loaded in {timing}ms"
        )
```

#### 2. Element Exists Check

**Purpose:** Assert that a critical DOM element is present (login button, product card, nav link, etc.).

**Config:**
```json
{"selector": "#add-to-cart", "timeout_ms": 5000}
```

**Implementation:**
```python
class ElementExistsCheck(BaseCheck):
    async def execute(self, page: Page, response: Response) -> CheckResult:
        try:
            await page.wait_for_selector(
                self.config["selector"],
                timeout=self.config.get("timeout_ms", 5000),
                state="visible",
            )
            return CheckResult(
                check_type="element_exists",
                status="pass",
                message=f"Element '{self.config['selector']}' found and visible",
            )
        except Exception:
            return CheckResult(
                check_type="element_exists",
                status="fail",
                message=f"Element '{self.config['selector']}' not found within "
                        f"{self.config.get('timeout_ms', 5000)}ms",
            )
```

#### 3. Status Code Check

**Purpose:** Verify the HTTP response code is as expected. Catches soft 404s and misconfigured redirects.

**Config:**
```json
{"expected_status": 200}
```

**Implementation:**
```python
class StatusCodeCheck(BaseCheck):
    async def execute(self, page: Page, response: Response) -> CheckResult:
        actual = response.status
        expected = self.config["expected_status"]
        return CheckResult(
            check_type="status_code",
            status="pass" if actual == expected else "fail",
            actual_value=str(actual),
            expected_value=str(expected),
            message=f"HTTP {actual}"
        )
```

#### 4. Screenshot Capture

**Purpose:** Not a pass/fail check — purely captures visual state. Always runs. Used for the screenshot gallery and as AI context.

**Config:** `{}` (no configuration)

**Note:** Screenshot is captured at the runner level, not as a check — every run produces a screenshot regardless of check configuration.

### Future Checks (Post-MVP)

| Check | Description |
|---|---|
| `text_contains` | Assert page body contains a specific string |
| `no_console_errors` | Fail if JavaScript console errors detected |
| `redirect_check` | Verify redirect chain ends at expected URL |
| `ssl_valid` | Check SSL certificate validity and expiry |
| `response_time_p95` | Statistical latency check over multiple samples |
| `visual_regression` | Pixel diff against baseline screenshot |

---

## 13. Screenshot Storage

### Decision: Azure Blob Storage (with local FS fallback)

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **Azure Blob Storage** | Durable, cheap ($0.018/GB), CDN-ready, integrates with Azure deploy | Requires Azure account | ✅ Production |
| Local filesystem | Zero config for dev | Not durable in containers, no CDN, breaks horizontal scale | ✅ Dev only |
| Supabase Storage | Integrated with Supabase DB | Ties you to Supabase, egress costs | Skip |

### Storage Adapter Pattern

```python
# worker/app/storage/blob_storage.py
from abc import ABC, abstractmethod

class StorageAdapter(ABC):
    @abstractmethod
    async def upload(self, data: bytes, key: str) -> str:
        """Upload bytes, return storage key."""

    @abstractmethod
    def get_url(self, key: str) -> str:
        """Return a publicly accessible URL for the key."""

class AzureBlobAdapter(StorageAdapter):
    def __init__(self, connection_string: str, container: str):
        from azure.storage.blob.aio import BlobServiceClient
        self.client = BlobServiceClient.from_connection_string(connection_string)
        self.container = container

    async def upload(self, data: bytes, key: str) -> str:
        async with self.client.get_blob_client(self.container, key) as blob:
            await blob.upload_blob(data, overwrite=True)
        return key

    def get_url(self, key: str) -> str:
        return f"https://{self.client.account_name}.blob.core.windows.net/{self.container}/{key}"

class LocalFSAdapter(StorageAdapter):
    def __init__(self, base_path: str):
        self.base_path = base_path

    async def upload(self, data: bytes, key: str) -> str:
        import aiofiles, os
        full_path = os.path.join(self.base_path, key)
        os.makedirs(os.path.dirname(full_path), exist_ok=True)
        async with aiofiles.open(full_path, "wb") as f:
            await f.write(data)
        return key

    def get_url(self, key: str) -> str:
        return f"/screenshots/{key}"  # served via static mount
```

### Folder Organization

```
screenshots/
  {user_id}/
    {website_id}/
      runs/
        {run_id}/
          {timestamp}.png
```

### Retention Strategy

- **MVP:** No automatic deletion. Screenshots accumulate.
- **Phase 4:** Add a `retention_days` setting per website (default: 90 days).
- **Implementation:** A weekly APScheduler job queries `screenshots` where `created_at < NOW() - retention_days` and deletes from both blob storage and the DB row.

---

## 14. AI Failure Explanation Layer

### Design Constraint

This is **not an agent**. It is a single LangChain chain invoked only when a run status is `failed` or `error`. It reads structured failure data and returns a plain-English paragraph. It does not take any actions.

### When AI Is Invoked

```python
# Called after run completes
if run.status in ("failed", "error") and settings.AI_ENABLED:
    explanation = await explain_failure(run_context)
    await run_repo.update_ai_explanation(run.id, explanation)
```

**AI is NOT invoked when:**
- Run status is `success` (cost savings)
- `AI_ENABLED = false` (default off; user opts in)
- Run status is `timeout` with no check results (insufficient context)

### Input Context

```python
@dataclass
class RunContext:
    url: str
    run_status: str
    http_status: int | None
    duration_ms: int
    console_errors: list[str]
    check_results: list[dict]  # [{check_type, status, message, actual, expected}]
    screenshot_url: str | None
```

### Prompt Structure

```python
SYSTEM_PROMPT = """You are a website monitoring assistant.
You receive structured data about a failed website check.
Your job is to write a clear, concise, non-technical explanation
(2-4 sentences) of what went wrong and what it likely means for the site.
Do not include jargon. Do not speculate beyond the data provided.
Do not mention Playwright, selectors, or internal tool names."""

USER_TEMPLATE = """
Website URL: {url}
HTTP Status: {http_status}
Load Time: {duration_ms}ms
Run Status: {run_status}

Check Results:
{check_results_formatted}

Console Errors (if any):
{console_errors_formatted}

Explain what failed and what it means.
"""
```

### LangChain Implementation

```python
# worker/app/ai/explainer.py
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from app.core.config import settings

def build_chain():
    llm = ChatOpenAI(
        model="gpt-4o-mini",   # cheap, fast, sufficient
        api_key=settings.OPENAI_API_KEY,
        max_tokens=300,
        temperature=0.2,
    )
    prompt = ChatPromptTemplate.from_messages([
        ("system", SYSTEM_PROMPT),
        ("human", USER_TEMPLATE),
    ])
    return prompt | llm | StrOutputParser()

_chain = None

async def explain_failure(ctx: RunContext) -> str:
    global _chain
    if _chain is None:
        _chain = build_chain()
    try:
        return await _chain.ainvoke({
            "url": ctx.url,
            "http_status": ctx.http_status or "N/A",
            "duration_ms": ctx.duration_ms,
            "run_status": ctx.run_status,
            "check_results_formatted": format_check_results(ctx.check_results),
            "console_errors_formatted": "\n".join(ctx.console_errors) or "None",
        })
    except Exception as e:
        return f"AI explanation unavailable: {e}"
```

### Model Recommendation

| Model | Cost/1K tokens | Quality | Recommendation |
|---|---|---|---|
| `gpt-4o-mini` | ~$0.00015 in / $0.0006 out | Excellent for summaries | ✅ **Default** |
| `claude-haiku-4-5` | ~$0.00025 in / $0.00125 out | Great reasoning | Good alternative |
| `gpt-3.5-turbo` | ~$0.0005 in / $0.0015 out | Acceptable | Fallback |

At 300 output tokens per explanation, `gpt-4o-mini` costs ~$0.0002 per failure explanation — negligible at any reasonable monitoring volume.

---

## 15. Sequence Diagrams

### Website Creation

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant API as FastAPI
    participant DB as PostgreSQL
    participant Q as Redis/RQ

    User->>FE: Fill website form, click Save
    FE->>API: POST /api/v1/websites
    API->>API: Validate schema (Pydantic)
    API->>DB: INSERT INTO websites
    DB-->>API: website row
    API->>DB: INSERT INTO checks (defaults)
    API->>Q: Enqueue immediate run (optional)
    API-->>FE: 201 WebsiteRead
    FE-->>User: Show website in dashboard
```

### Scheduled Run

```mermaid
sequenceDiagram
    participant SCHED as APScheduler
    participant DB as PostgreSQL
    participant Q as Redis Queue
    participant W as RQ Worker
    participant PW as Playwright
    participant BLOB as Blob Storage
    participant AI as LangChain

    SCHED->>DB: SELECT websites WHERE next_run_at <= NOW()
    DB-->>SCHED: [website_1, website_2]
    SCHED->>DB: UPDATE websites SET next_run_at = NOW() + interval
    SCHED->>Q: enqueue(run_checks, website_id)

    Q->>W: dequeue job
    W->>DB: INSERT INTO runs (status=running)
    W->>PW: launch browser, goto(url)
    PW-->>W: response + page
    W->>PW: execute checks
    PW-->>W: check results
    W->>PW: screenshot(full_page=True)
    PW-->>W: screenshot bytes
    W->>BLOB: upload screenshot
    BLOB-->>W: storage_key
    W->>DB: INSERT check_results
    W->>DB: UPDATE runs (status=failed, ai_explanation=NULL)
    W->>AI: explain_failure(context)
    AI-->>W: plain English explanation
    W->>DB: UPDATE runs SET ai_explanation=...
    W->>DB: UPDATE websites SET last_run_status=failed
```

### Successful Check

```mermaid
sequenceDiagram
    participant W as Worker
    participant PW as Playwright
    participant DB as PostgreSQL

    W->>PW: goto("https://example.com", timeout=30s)
    PW-->>W: HTTP 200, page loaded in 1200ms
    W->>PW: wait_for_selector("#hero-cta")
    PW-->>W: element found
    W->>DB: INSERT check_results (all pass)
    W->>DB: UPDATE runs SET status=success
    Note over W,DB: AI NOT invoked (success)
```

### Failed Check

```mermaid
sequenceDiagram
    participant W as Worker
    participant PW as Playwright
    participant DB as PostgreSQL
    participant AI as LangChain

    W->>PW: goto("https://example.com")
    PW-->>W: HTTP 200
    W->>PW: wait_for_selector("#checkout-btn", timeout=5s)
    PW-->>W: TimeoutError: element not found
    W->>DB: INSERT check_results (status=fail)
    W->>DB: UPDATE runs SET status=failed
    W->>AI: explain_failure({url, checks, errors})
    AI-->>W: "The checkout button was missing from the page..."
    W->>DB: UPDATE runs SET ai_explanation=...
```

### AI Explanation

```mermaid
sequenceDiagram
    participant W as Worker
    participant CHAIN as LangChain Chain
    participant LLM as OpenAI gpt-4o-mini

    W->>CHAIN: ainvoke(RunContext)
    CHAIN->>CHAIN: Format prompt from template
    CHAIN->>LLM: Chat completion request
    LLM-->>CHAIN: "The page returned a 404 error..."
    CHAIN->>CHAIN: StrOutputParser strips formatting
    CHAIN-->>W: plain string explanation
```

---

## 16. Docker Architecture

### Directory Structure

```
docker/
├── docker-compose.yml
└── docker-compose.prod.yml
```

### Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM python:3.11-slim

WORKDIR /app

# System dependencies
RUN apt-get update && apt-get install -y \
    libpq-dev gcc \
    && rm -rf /var/lib/apt/lists/*

# Python dependencies
COPY pyproject.toml .
RUN pip install --no-cache-dir -e ".[prod]"

COPY app/ ./app/
COPY alembic.ini .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Worker Dockerfile

```dockerfile
# worker/Dockerfile
FROM python:3.11-slim

WORKDIR /app

# Playwright system dependencies
RUN apt-get update && apt-get install -y \
    wget curl gnupg libglib2.0-0 libnss3 libatk1.0-0 \
    libatk-bridge2.0-0 libcups2 libdrm2 libxkbcommon0 \
    libxcomposite1 libxdamage1 libxfixes3 libxrandr2 \
    libgbm1 libasound2 \
    && rm -rf /var/lib/apt/lists/*

COPY pyproject.toml .
RUN pip install --no-cache-dir -e ".[prod]"

# Install Playwright browsers
RUN playwright install chromium
RUN playwright install-deps chromium

COPY app/ ./app/

# Default: run RQ worker. Override CMD for scheduler.
CMD ["rq", "worker", "--url", "${REDIS_URL}", "default"]
```

### Frontend Dockerfile

```dockerfile
# frontend/Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json .
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

### `docker-compose.yml` (Development)

```yaml
version: "3.9"

services:
  # ── PostgreSQL ─────────────────────────────────────────
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: watcher
      POSTGRES_PASSWORD: watcher
      POSTGRES_DB: watcher
    volumes:
      - pg_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U watcher"]
      interval: 5s
      timeout: 5s
      retries: 5

  # ── Redis ──────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

  # ── Backend API ────────────────────────────────────────
  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgresql+asyncpg://watcher:watcher@db:5432/watcher
      REDIS_URL: redis://redis:6379/0
      SECRET_KEY: dev-secret-change-in-production
      APP_ENV: development
      DEBUG: "true"
      STORAGE_BACKEND: local
      LOCAL_STORAGE_PATH: /data/screenshots
    volumes:
      - ./backend:/app        # hot reload in dev
      - screenshots:/data/screenshots
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

  # ── RQ Worker ─────────────────────────────────────────
  worker:
    build:
      context: ./worker
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgresql+psycopg2://watcher:watcher@db:5432/watcher
      REDIS_URL: redis://redis:6379/0
      STORAGE_BACKEND: local
      LOCAL_STORAGE_PATH: /data/screenshots
      AI_ENABLED: "false"
    volumes:
      - ./worker:/app
      - screenshots:/data/screenshots
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    command: rq worker --url redis://redis:6379/0 default

  # ── Scheduler ─────────────────────────────────────────
  scheduler:
    build:
      context: ./worker
      dockerfile: Dockerfile
    environment:
      DATABASE_URL: postgresql+psycopg2://watcher:watcher@db:5432/watcher
      REDIS_URL: redis://redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    command: python -m app.scheduler.scheduler

  # ── Frontend ───────────────────────────────────────────
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:80"
    depends_on:
      - api

volumes:
  pg_data:
  redis_data:
  screenshots:
```

---

## 17. Azure Deployment Architecture

### Services Used

| Azure Service | Purpose |
|---|---|
| Azure Container Registry (ACR) | Store Docker images |
| Azure Container Apps (ACA) | Run containers (API, Worker, Scheduler, Frontend) |
| Azure Database for PostgreSQL – Flexible Server | Managed Postgres |
| Azure Cache for Redis | Managed Redis |
| Azure Blob Storage | Screenshot persistence |
| Azure Key Vault | Secrets management |

### Architecture Diagram

```
Internet
    │ HTTPS
    ▼
Azure Container Apps Environment
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│  ┌──────────────┐   REST   ┌──────────────┐                   │
│  │   Frontend   │─────────►│  API Service │                   │
│  │  (ACA app)   │          │  (ACA app)   │                   │
│  └──────────────┘          └──────┬───────┘                   │
│                                   │                           │
│                      ┌────────────┼─────────────┐             │
│                      ▼            ▼             ▼             │
│               ┌──────────┐ ┌──────────┐ ┌────────────┐       │
│               │ Azure DB │ │  Redis   │ │ Blob Store │       │
│               │ Postgres │ │  Cache   │ │            │       │
│               └──────────┘ └──────┬───┘ └────────────┘       │
│                                   │                           │
│                      ┌────────────┼──────────────┐            │
│                      ▼                           ▼            │
│               ┌──────────────┐        ┌──────────────────┐   │
│               │  RQ Worker   │        │    Scheduler     │   │
│               │  (ACA app)   │        │    (ACA app)     │   │
│               └──────────────┘        └──────────────────┘   │
│                                                                │
└────────────────────────────────────────────────────────────────┘
            ▲
    Images pulled from
    Azure Container Registry
```

### Container App Configurations

```yaml
# API Service
name: watcher-api
image: watcher.azurecr.io/backend:latest
resources:
  cpu: 0.5
  memory: 1Gi
replicas:
  min: 1
  max: 3
scale_rules:
  - name: http-scale
    http:
      concurrent_requests: 10
ingress:
  external: true
  target_port: 8000

# Worker Service
name: watcher-worker
image: watcher.azurecr.io/worker:latest
resources:
  cpu: 1.0          # Playwright needs more CPU
  memory: 2Gi
replicas:
  min: 1
  max: 3
scale_rules:
  - name: queue-scale
    custom:
      type: redis
      metadata:
        address: "<redis-host>:6380"
        listLength: "5"
        listName: "rq:queue:default"
ingress:
  external: false   # No public ingress needed

# Scheduler
name: watcher-scheduler
image: watcher.azurecr.io/worker:latest
command: ["python", "-m", "app.scheduler.scheduler"]
resources:
  cpu: 0.25
  memory: 512Mi
replicas:
  min: 1
  max: 1            # Only one scheduler instance ever
```

### Environment Variables and Secrets

```bash
# Stored in Azure Key Vault, referenced by ACA secret bindings
DATABASE_URL         # postgresql+asyncpg://...
REDIS_URL            # rediss://...
SECRET_KEY           # Random 64-char string
AZURE_STORAGE_CONNECTION_STRING
OPENAI_API_KEY
```

---

## 18. CI/CD

### GitHub Actions Workflows

#### `ci.yml` — Runs on every PR

```yaml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  lint-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install ruff mypy
      - run: ruff check backend/ worker/
      - run: mypy backend/app worker/app

  test-backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        options: --health-cmd "redis-cli ping"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -e "backend[test]"
      - run: pytest backend/tests -v --tb=short
        env:
          DATABASE_URL: postgresql+asyncpg://test:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379/0
          SECRET_KEY: test-secret

  lint-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: cd frontend && npm ci
      - run: cd frontend && npm run lint
      - run: cd frontend && npm run type-check
```

#### `deploy.yml` — Runs on merge to `main`

```yaml
name: Deploy

on:
  push:
    branches: [main]

env:
  REGISTRY: watcher.azurecr.io
  RESOURCE_GROUP: rg-website-watcher
  ACA_ENVIRONMENT: watcher-env

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [backend, worker, frontend]
    steps:
      - uses: actions/checkout@v4

      - name: Azure Login
        uses: azure/login@v2
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}

      - name: ACR Login
        run: az acr login --name watcher

      - name: Build & Push
        run: |
          docker build \
            -t $REGISTRY/${{ matrix.service }}:${{ github.sha }} \
            -t $REGISTRY/${{ matrix.service }}:latest \
            ./${{ matrix.service }}
          docker push $REGISTRY/${{ matrix.service }}:${{ github.sha }}
          docker push $REGISTRY/${{ matrix.service }}:latest

  deploy:
    runs-on: ubuntu-latest
    needs: build-and-push
    steps:
      - name: Azure Login
        uses: azure/login@v2
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}

      - name: Deploy API
        run: |
          az containerapp update \
            --name watcher-api \
            --resource-group $RESOURCE_GROUP \
            --image $REGISTRY/backend:${{ github.sha }}

      - name: Deploy Worker
        run: |
          az containerapp update \
            --name watcher-worker \
            --resource-group $RESOURCE_GROUP \
            --image $REGISTRY/worker:${{ github.sha }}

      - name: Deploy Scheduler
        run: |
          az containerapp update \
            --name watcher-scheduler \
            --resource-group $RESOURCE_GROUP \
            --image $REGISTRY/worker:${{ github.sha }}

      - name: Deploy Frontend
        run: |
          az containerapp update \
            --name watcher-frontend \
            --resource-group $RESOURCE_GROUP \
            --image $REGISTRY/frontend:${{ github.sha }}

      - name: Run Migrations
        run: |
          az containerapp exec \
            --name watcher-api \
            --resource-group $RESOURCE_GROUP \
            --command "alembic upgrade head"
```

### Required GitHub Secrets

```
AZURE_CREDENTIALS          # Service principal JSON
```

---

## 19. Monitoring and Logging

### Structured Logging

All services use `structlog` with JSON output. Every log line includes:

```json
{
  "timestamp": "2026-06-18T12:00:00.123Z",
  "level": "info",
  "service": "api",
  "request_id": "uuid",
  "event": "run.completed",
  "website_id": "uuid",
  "run_id": "uuid",
  "status": "failed",
  "duration_ms": 12340
}
```

### Health Endpoints

```python
# backend/app/api/v1/health.py
@router.get("/health")
async def health():
    return {"status": "ok"}

@router.get("/health/ready")
async def readiness(db: AsyncSession = Depends(get_db)):
    try:
        await db.execute(text("SELECT 1"))
        return {"status": "ready", "db": "ok"}
    except Exception as e:
        raise HTTPException(503, detail=f"DB unavailable: {e}")
```

### Log Aggregation

In Azure Container Apps, logs are automatically forwarded to **Azure Monitor / Log Analytics**. Query with KQL:

```kql
ContainerAppConsoleLogs
| where ContainerAppName == "watcher-worker"
| where Log contains "status=failed"
| project TimeGenerated, Log
| order by TimeGenerated desc
```

### Key Metrics to Track (Future)

| Metric | Description |
|---|---|
| `runs.total` | Total runs per hour |
| `runs.failed_rate` | % failed in rolling window |
| `runs.duration_p95` | 95th percentile run duration |
| `worker.queue_depth` | RQ queue backlog |
| `ai.invocations` | AI calls per hour (cost control) |

---

## 20. Security

### Input Validation

All external input passes through Pydantic schemas before touching the database. URL fields are validated with `HttpUrl` type:

```python
class WebsiteCreate(BaseModel):
    url: HttpUrl
    name: str = Field(min_length=1, max_length=255)
    interval_minutes: int = Field(ge=1, le=10080)  # 1 min to 1 week
```

### Rate Limiting

FastAPI + `slowapi` (wraps `limits` library):

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@router.post("/auth/login")
@limiter.limit("10/minute")
async def login(request: Request, ...):
    ...
```

### Secrets Management

- **Development:** `.env` files (gitignored)
- **Production:** Azure Key Vault, referenced as Container App secrets — never in environment variables as plaintext in CI
- **Rule:** `SECRET_KEY`, `DATABASE_URL`, `OPENAI_API_KEY` must never appear in Git history

### SQL Injection Prevention

SQLAlchemy's ORM and parameterized queries are used exclusively. Raw SQL (e.g. the `SELECT 1` health check) uses `text()` with no user input interpolation.

### Authorization

All website/check/run endpoints assert ownership:

```python
# services/website_service.py
async def get_website(website_id: str, current_user_id: str) -> Website:
    website = await self.repo.get_by_id(website_id)
    if not website:
        raise NotFoundError("Website not found")
    if str(website.user_id) != current_user_id:
        raise ForbiddenError("Access denied")
    return website
```

### Container Security

- Non-root user in Dockerfiles (`USER appuser`)
- No `--privileged` flag
- Read-only root filesystem where possible
- Playwright runs Chromium with `--no-sandbox` (required in Docker) — mitigated by running in an isolated container with no access to the host network beyond outbound HTTPS

### XSS Prevention

- API returns JSON only (no HTML rendering)
- Frontend uses React (automatic JSX escaping)
- `Content-Security-Policy` header via nginx

---

## 21. MVP Roadmap

### Phase 1: Core Backend + Frontend (Days 1–5)

**Goal:** Working CRUD API with auth and a functional React dashboard.

| Task | Complexity | Est. Time |
|---|---|---|
| PostgreSQL schema + Alembic migrations | Low | 0.5 day |
| FastAPI project scaffold (models, schemas, repos, services) | Medium | 1 day |
| Auth endpoints (register, login, JWT) | Low | 0.5 day |
| Website CRUD endpoints | Low | 0.5 day |
| Check CRUD endpoints | Low | 0.5 day |
| React frontend scaffold (Vite, Tailwind, routing) | Low | 0.5 day |
| Dashboard + website list + forms | Medium | 1 day |
| Docker Compose dev setup | Low | 0.5 day |

**Phase 1 Done:** User can register, log in, add websites with checks, see them in a dashboard.

---

### Phase 2: Worker + Playwright (Days 6–11)

**Goal:** Automated browser checks running on a schedule.

| Task | Complexity | Est. Time |
|---|---|---|
| RQ worker setup + Redis | Low | 0.5 day |
| APScheduler integration | Low | 0.5 day |
| Playwright runner scaffold | Medium | 1 day |
| PageLoad check | Low | 0.5 day |
| ElementExists check | Low | 0.5 day |
| StatusCode check | Low | 0.25 day |
| Screenshot capture + local storage | Low | 0.5 day |
| Run result persistence (DB writes) | Medium | 0.5 day |
| Run history UI + check result display | Medium | 1 day |
| Screenshot viewer in frontend | Low | 0.5 day |

**Phase 2 Done:** Checks run automatically, results appear in the UI, screenshots visible.

---

### Phase 3: AI + Notifications (Days 12–15)

**Goal:** Failures explain themselves; users get notified.

| Task | Complexity | Est. Time |
|---|---|---|
| LangChain explainer integration | Low | 0.5 day |
| AI explanation display in run detail UI | Low | 0.25 day |
| Email notification on failure (SMTP) | Medium | 1 day |
| Webhook notification (HTTP POST) | Low | 0.5 day |
| Notification threshold logic | Low | 0.5 day |

**Phase 3 Done:** Failures show AI explanations, users receive email/webhook alerts.

---

### Phase 4: Deployment + CI/CD (Days 16–21)

**Goal:** Running in Azure with automated deploys from GitHub.

| Task | Complexity | Est. Time |
|---|---|---|
| Production Dockerfiles | Low | 0.5 day |
| Azure Container Registry setup | Low | 0.5 day |
| Azure Container Apps setup (all services) | Medium | 1 day |
| Azure PostgreSQL + Redis provisioning | Low | 0.5 day |
| Azure Blob Storage setup | Low | 0.25 day |
| GitHub Actions CI workflow | Low | 0.5 day |
| GitHub Actions deploy workflow | Medium | 1 day |
| End-to-end smoke test on production | Low | 0.5 day |

**Phase 4 Done:** Production deployment live, deploys automated on every `main` merge.

**Total Estimate: ~18 working days (3.5 weeks)**

---

## 22. Future Improvements

### Notifications

- **Slack Webhook:** Post run failure summary + screenshot URL to a Slack channel
- **Email (SendGrid/SES):** Formatted HTML failure report with embedded screenshot thumbnail
- **PagerDuty / OpsGenie:** Escalation for high-priority sites

### Analytics

- Run history charts: success/failure rate over 7d/30d/90d
- Performance trend: page load time over time
- Per-check pass rate analytics

### Visual Regression

- Capture baseline screenshot per website
- On each run: pixel diff against baseline using `Pillow`
- Fail if diff exceeds configurable threshold
- Show side-by-side diff in UI

### Multi-Step Journeys

- Allow users to define a sequence of actions (click button, fill form, navigate)
- Stored as a JSON script: `[{action: "click", selector: "#login"}, {action: "fill", selector: "#email", value: "..."}]`
- Executed by Playwright step-by-step

### Authentication Improvements

- Google OAuth via Supabase Auth (drop-in)
- GitHub OAuth
- Magic link email login

### Team Accounts

- Organizations table with many-to-many user membership
- Websites scoped to organization, not user
- Viewer / Editor / Admin roles

### Self-Healing Selectors (Future)

- If an `element_exists` check fails, use LLM with screenshot to suggest an updated selector
- Present suggestion to user in the UI — do not auto-apply
- Store selector history

### MCP Tools and Automation Workflows

Website Watcher is well-positioned to expose an MCP (Model Context Protocol) server that allows Claude and other AI agents to:

- `list_websites()` — enumerate monitored sites and their statuses
- `get_run(run_id)` — fetch detailed run results for analysis
- `trigger_run(website_id)` — kick off an ad-hoc check from within an AI workflow
- `get_screenshot(run_id)` — retrieve screenshot URL for visual analysis
- `explain_failure(run_id)` — invoke the AI explainer and return the result to an agent

This enables agents to incorporate Website Watcher into broader automation workflows:

```
User: "Check if my site deployed correctly"
Agent → trigger_run(website_id)
Agent → get_run(run_id) [polls until complete]
Agent → get_screenshot(run_id)
Agent → Analyze screenshot visually
Agent → Report: "Deploy looks good — all checks passed, screenshot confirms homepage loaded"
```

The MCP server can be implemented as a FastAPI-based extension under `/mcp/` in the backend, following the MCP specification for tool exposure.

---

## 23. Tradeoffs and Design Decisions

### 1. RQ vs Celery

**Decision: RQ**

Celery is the industry standard, but its configuration surface is enormous: brokers, result backends, routing, serializers, worker pools. For one developer with one queue and one task type, this is all accidental complexity. RQ is 100 lines to get running, Redis-native, and handles the job lifecycle without ceremony. The only RQ limitation — no native priority queues — is not a requirement in this MVP.

### 2. APScheduler vs Dedicated Cron

**Decision: APScheduler inside worker**

An external cron service (Kubernetes CronJob, Azure Scheduler) introduces more infrastructure. APScheduler runs inside the worker process with a 30-second poll interval. The poll-and-enqueue pattern is simple, debuggable, and survives restarts. The downside — it runs as a separate container — is offset by Azure Container Apps' ability to scale it to exactly 1 replica with near-zero cost.

### 3. JWT vs Supabase Auth

**Decision: JWT**

Supabase Auth is excellent but optimizes for speed-of-setup over portability. Self-hosted JWT in 100 lines of Python is completely understood, has no external dependency, works offline, and can be migrated to any auth provider later without database changes. The tradeoff is owning security — mitigated by well-tested bcrypt + python-jwt libraries.

### 4. Azure Blob vs Supabase Storage

**Decision: Azure Blob (with local FS for dev)**

Since the deployment target is Azure Container Apps, Azure Blob Storage is the natural fit: same billing account, same IAM model, same region, and the `azure-storage-blob` SDK is first-class. Supabase Storage would require a Supabase account and introduces a second vendor. The StorageAdapter abstraction means the decision is reversible.

### 5. Monorepo vs Separate Repos

**Decision: Monorepo**

Three services (frontend, backend, worker) that share types, Compose configuration, and CI pipelines are more manageable in one repository for a single developer. The overhead of coordinating cross-repo version bumps is not worth it at this scale. The `shared/` folder handles the only real cross-service Python dependency.

### 6. LangChain vs Direct OpenAI SDK

**Decision: LangChain**

For a single chain with one prompt, LangChain is technically more than needed. The justification is forward compatibility: if the AI layer grows (adding retrieval, structured output, multi-step reasoning), the LangChain abstraction prevents a rewrite. The cost is a heavier dependency; mitigated by using `langchain-openai` as a thin integration package.

### 7. Async FastAPI + Sync RQ Worker

**Decision: Async API, sync-compatible worker**

FastAPI and SQLAlchemy use async throughout the API service. RQ workers are synchronous by default (they spawn threads). The worker uses `asyncio.run()` inside each RQ task to call the async Playwright runner, which is correct and well-supported. This means the worker maintains two SQLAlchemy session factories: one async (for Playwright execution) and one sync (for RQ job management). The complexity is small and contained in `worker/app/db/session.py`.

### 8. What Was Deliberately Left Out

| Excluded | Why |
|---|---|
| Test coverage >80% | MVP velocity. Add after each phase ships. |
| OpenTelemetry traces | Complexity without immediate value. Add post-launch. |
| Rate limiting per-user | Overkill for MVP; add with team accounts. |
| Database connection pooling (PgBouncer) | Single-user MVP won't stress Postgres connections. |
| Kubernetes / Helm | Azure Container Apps handles orchestration. K8s is 3x the operational burden. |
| GraphQL API | REST is sufficient; GraphQL adds schema management overhead. |
| Feature flags | No team, no staged rollouts needed. |

---

*End of Technical Report*

---

> **Next Steps**
> 1. Review and approve this document
> 2. Stand up local Docker Compose environment
> 3. Begin Phase 1: database migrations and FastAPI scaffold
> 4. Create GitHub repository with branch protection on `main`
> 5. Set up Azure resource group and Container Registry
