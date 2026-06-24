# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Web vulnerability scanning and report management platform. Graduation design project — enterprise-usable modular MVP for scanning web apps (SQL injection, XSS, info leakage, directory traversal, sensitive file exposure, weak passwords, port scanning, HTTP method issues), managing assets, tracking vulnerability lifecycle, and generating reports.

## Repository Layout

The repo root is a **planning/meta layer**. The actual application source code lives in the git worktree:

```
.worktrees/phase-1-foundation/
  backend/              # Python + FastAPI
  frontend/             # Vue 3 + Vite
  docs/                 # Design docs
  docker-compose.yml    # MySQL 8.4 + DVWA demo target
  start.ps1 / start.cmd # One-click launcher (depends on launcher_helpers.ps1)
```

All development commands below assume you are in `.worktrees/phase-1-foundation/`.

## Common Commands

### One-Click Start
```powershell
.\start.ps1          # Handles MySQL, DVWA, venv, deps, init, starts both servers
.\start.cmd          # Batch wrapper
```

### Backend (from `backend/`)
```bash
.\.venv\Scripts\python -m pip install -e ".[dev]"
.\.venv\Scripts\python -m app.init_data           # Create tables + seed data (roles, admin user, default policy, report template, fix templates)
.\.venv\Scripts\python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
.\.venv\Scripts\python -m pytest -v               # Run all tests
.\.venv\Scripts\python -m pytest tests/path/test_file.py::test_name -v  # Run single test
.\.venv\Scripts\python -m ruff check .             # Lint (line-length 100, target py311, rules: E F I UP B)
.\.venv\Scripts\python -m ruff check --fix .       # Lint + auto-fix
```

### Frontend (from `frontend/`)
```bash
npm install
npm run dev                    # Dev server on :5173
npm run build                  # Production build (vue-tsc --noEmit + vite build)
npm run test:unit -- --run     # Vitest unit tests (jsdom environment)
npm run test:unit -- --watch   # Watch mode
npm run test:unit -- --run src/tests/ViewName.spec.ts  # Run single spec file
npm run lint                   # Type check (vue-tsc --noEmit)
```

### Database
```bash
docker compose up -d mysql     # MySQL on 127.0.0.1:3306
docker compose up -d dvwa      # DVWA demo target on 127.0.0.1:82
# Falls back to SQLite (backend/vulnscan-dev.db) when Docker unavailable
```

Default admin credentials: `admin` / `admin123`

## Environment Variables

Backend settings are in `backend/.env` (auto-generated from `.env.example` by start.ps1):
- `DATABASE_URL` — defaults to `mysql+pymysql://vulnscan:vulnscan@127.0.0.1:3306/vulnscan`; start.ps1 overrides to `sqlite:///./vulnscan-dev.db` when Docker unavailable
- `SECRET_KEY` — JWT signing key; validator rejects the default `change-this-local-development-secret` outside dev/test envs
- `APP_ENV` — `development`, `test`, or `production`
- `ACCESS_TOKEN_EXPIRE_MINUTES` — default 120

Frontend: `VITE_API_BASE_URL=http://127.0.0.1:8000/api/v1` in `frontend/.env`

## Backend Architecture

FastAPI app with layered architecture, all under `backend/app/`:

- **`api/`** — Route handlers. `deps.py` provides `DbSession`, `CurrentUser`, and `require_role()` dependency.
- **`core/`** — `config.py` (pydantic-settings, `@lru_cache`), `security.py` (JWT + bcrypt via `python-jose`), `exceptions.py` (BizError hierarchy: `NotFoundException(404)`, `UnauthorizedError(401)`, `ForbiddenError(403)`, `ConflictError(409)`).
- **`db/`** — SQLAlchemy `DeclarativeBase`, engine/session setup. Auto-detects SQLite vs MySQL from the connection URL.
- **`models/`** — 20 ORM models across 7 domain groups (user, asset, scan, vulnerability, report, system, monitor). All re-exported from `__init__.py` for Alembic discovery.
- **`schemas/`** — Pydantic request/response schemas per domain.
- **`services/`** — Business logic. Each domain has its own service module.
- **`services/detection/`** — Modular scanning engine using strategy pattern. `BaseDetector` subclass per vuln type (sqli, xss, info_leak, directory_traversal, sensitive_file, http_method, weak_password, port_scan), registered in `executor.py`'s `DETECTORS_MAP`. Orchestrated via `execute_scan()` using async httpx.
- **`services/monitor_service.py`** — Real-time attack detection via regex matching. Uses `analyze_request()` / `analyze_response()` functions. **Separate from the batch scan engine** — independent code path, different pattern sets (~60 regexes across 7 attack types).
- **`services/ws_manager.py`** — Global WebSocket `ConnectionManager` singleton for broadcasting real-time attack alerts to connected frontends.
- **`api/monitor.py`** — Reverse proxy endpoint (`/api/v1/monitor/proxy`) that intercepts traffic, runs request/response attack analysis, stores alerts, and broadcasts via WebSocket. Also exposes alert CRUD and stats endpoints.

Key conventions:
- App factory: `create_app()` in `main.py`
- API prefix: `/api/v1`
- All API responses use `{code, message, data}` envelope; paginated responses add `{total, page, page_size}`
- Four fixed roles: `admin`, `security_admin`, `handler`, `auditor`
- CORS allows `localhost:5173` and `localhost:3000`
- `SECRET_KEY` validator rejects default values outside dev/test environments
- Alembic is a dependency and `alembic.ini` exists, but migration scaffolding isn't set up yet — currently uses `Base.metadata.create_all()` via `init_data`

### Auth Flow

1. `POST /api/v1/auth/login` with username/password → returns JWT access token
2. Frontend stores token in `localStorage` (keys: `token`, `userName`)
3. Frontend Axios instance auto-injects `Authorization: Bearer <token>` header
4. Backend `get_current_user()` decodes JWT, looks up `User` from DB, returns ORM object
5. `require_role(*codes)` dependency checks `user.role.code` against allowed roles

### Dual Detection Architecture

The system has **two independent scanning modalities**:

| Aspect | Batch Scan Engine | Real-Time Proxy Scanner |
|--------|------------------|------------------------|
| Entry point | `services/detection/executor.py` (`execute_scan()`) | `services/monitor_service.py` (`analyze_request()` / `analyze_response()`) |
| Trigger | Scheduled scan tasks (offline) | Live HTTP traffic proxied through `/api/v1/monitor/proxy` |
| Detection method | Error-based regex + differential analysis + active probes (HTTP/socket) | Regex-only matching (~60 patterns) on request/response |
| Vuln types covered | 8 (sqli, xss, info_leak, directory_traversal, sensitive_file, http_method, weak_password, port_scan) | 7 (sqli, xss, directory_traversal, file_upload, cmd_injection, info_leak, csrf) |
| HTTP client | `httpx.AsyncClient` (makes own requests) | `httpx.AsyncClient` (forwards proxied traffic) |
| Results | `VulnFinding` dataclass → saved to `vulnerabilities` table | dict → saved to `attack_alerts` table + WebSocket broadcast |

### Vulnerability Lifecycle State Machine

```
pending → confirmed → assigned → fixing → retest → fixed → closed
               ↘ false_positive
```

Status transitions are managed via dedicated API endpoints:
- `POST /api/v1/vulnerabilities/{id}/confirm` — `pending` → `confirmed` or `pending` → `false_positive`
- `POST /api/v1/vulnerabilities/{id}/assign` — `confirmed` → `assigned` (sets `assigned_to` user)
- `POST /api/v1/vulnerabilities/{id}/fix` — `assigned` → `fixing` (requires `fix_description`)
- `POST /api/v1/vulnerabilities/{id}/retest` — `fixing` → `retest`
- `POST /api/v1/vulnerabilities/{id}/close` — `retest` → `closed`

Each status change creates a `VulnStatusHistory` record for audit trail.

### Role-Permission Matrix

| Role Code | Dashboard | Assets | Scan Tasks | Vulnerabilities | Fix Templates | Reports | Monitor | System (Users/Config) |
|-----------|-----------|--------|------------|-----------------|---------------|---------|---------|----------------------|
| `admin` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `security_admin` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| `handler` | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ | ✗ |
| `auditor` | ✓ | ✓ | ✗ | ✓ (read-only) | ✗ | ✓ | ✗ | ✗ |

### Monitor Proxy Subsystem (`api/monitor.py`)

The most complex subsystem in the app. Key behaviors:

- **Proxy endpoint**: `/api/v1/monitor/proxy` and `/api/v1/monitor/proxy/{path}` accept all HTTP methods
- **Target resolution**: from `?target=` query param → Referer header → `monitor_proxy_target` cookie
- **Request forwarding**: strips host/origin/referer headers, forwards body to target server via httpx
- **Attack detection pipeline**: `analyze_request()` runs before forwarding, `analyze_response()` after — both from `services/monitor_service.py`
- **Alert persistence**: each finding creates an `AttackAlert` row + broadcasts via WebSocket
- **HTML rewriting**: rewrites `href`, `src`, `action` attributes + injects hidden `target` inputs into GET forms so all navigation stays within the proxy
- **Cookie handling**: rewrites `Set-Cookie` Path to `/api/v1/monitor/proxy`, strips Domain, remembers target in `monitor_proxy_target` cookie
- **DVWA integration**: auto-sets `security=low` cookie when proxying to DVWA (port 82), overriding DVWA's default `impossible` mode
- **Error pages**: renders styled HTML error page for GET/browser requests, JSON for API requests

### WebSocket Endpoint

- Path: `/api/v1/monitor/ws`
- Protocol: server pushes `{"type": "new_alert", "data": {...}}` on each new attack alert
- Heartbeat: client sends `"ping"`, server replies `"pong"`
- No authentication on the WebSocket handshake — any client can connect

### Key Architectural Constraints

- **No async SQLAlchemy** — all database access is synchronous. Do not use `AsyncSession` or async query patterns.
- **No task queue** (no Celery, no Redis) — background scan execution uses in-process `asyncio` + `ThreadPoolExecutor` (`run_scan_sync()` wrapper in `executor.py`).
- **Database URL auto-detection** — `db/session.py` inspects the connection URL scheme: SQLite gets `check_same_thread=False` + no pooling; MySQL gets `pool_size=10, max_overflow=20`.
- **`AttackAlert` table is created imperatively** in `main.py`'s startup event (`create(engine, checkfirst=True)`) rather than via Alembic. All other tables are managed through `init_data.py` (`Base.metadata.create_all()`).
- **Alembic is configured but has no migration versions** — schema changes go through `create_all()` for now. When adding migrations, create revision files in `alembic/versions/`.
- **SQLite fallback is runtime-only** — the `start.ps1` launcher sets `DATABASE_URL=sqlite:///./vulnscan-dev.db` as an environment variable when Docker is unavailable. The `.env` file always references MySQL.
- **DVWA is purpose-integrated** — the proxy auto-sets `security=low` cookie for DVWA targets (port 82), overriding DVWA's default `impossible` mode. The `/recommended-target` endpoint probes both Docker hostname and localhost to auto-discover DVWA.

### Seed Data (`app.init_data`)

Creates on first run: 4 roles, admin user (admin/admin123), default scan policy (all 8 detect types enabled), default report template, 8 fix suggestion templates (one per vulnerability type with step-by-step remediation guides and code examples).

## Frontend Architecture

Vue 3 Composition API (`<script setup>`) with TypeScript, all under `frontend/src/`:

- **`api/http.ts`** — Single file with Axios instance (auto Bearer token injection, 401 redirect) and all API call functions.
- **`router/index.ts`** — 9 routes (login, dashboard, assets, scan-tasks, vulnerabilities, fix-suggestions, reports, monitor, system) + navigation guard that redirects to `/login` when no token in localStorage.
- **`stores/app.ts`** — Minimal Pinia store.
- **`components/layout/AppShell.vue`** — Left sidebar (232px) + top header + main content layout.
- **`views/`** — One view per route: Login, Dashboard, Assets, ScanTasks, Vulnerabilities, Reports, System, Monitor, FixSuggestions.
- **`tests/`** — Vitest unit tests (9 spec files, one per main view).

Key conventions:
- Token in `localStorage` (keys: `token`, `userName`, `userRole`)
- All API functions consolidated in `api/http.ts` (no per-module files). Axios response interceptor unwraps `response.data` on success; 401 errors trigger hard redirect (`window.location.href`) to `/login`.
- Element Plus for UI components (registered globally via `app.use(ElementPlus)` — no on-demand/tree-shaking), ECharts for charts
- `@` path alias maps to `src/` (configured in both `vite.config.ts` and `tsconfig.json`)
- Vitest config embedded in `vite.config.ts` using `vitest/config` export: `globals: true`, `environment: 'jsdom'`
- Production build uses code-splitting via `rolldownOptions.manualChunks`: vue-vendor, element-plus, http-vendor, vendor
- **Auth state is localStorage-based** — there is no Pinia auth store, no refresh token logic, and no token expiry handling on the frontend
- **Routes are eagerly imported** — no dynamic `import()` per route; all views load at initial bundle time
- **No shared/reusable components** beyond `AppShell.vue` — each view contains its own UI patterns directly
- **No `env.d.ts`** — there is no explicit `declare module '*.vue'`; Vue SFC type support relies on `vue-tsc`/IDE plugin. The API base URL uses a manual `ImportMeta` type cast in `http.ts`.
- **Frontend test pattern**: all view tests use `vi.mock('@/api/http', ...)` to mock the API module, with `vi.hoisted()` for mock factories (required because `vi.mock` is hoisted above imports)

### Frontend Routes

| Path | View | Description |
|------|------|-------------|
| `/login` | LoginView | Login form |
| `/` | DashboardView | Stats dashboard |
| `/assets` | AssetsView | Asset management |
| `/scan-tasks` | ScanTasksView | Scan task CRUD |
| `/vulnerabilities` | VulnerabilitiesView | Vulnerability list + lifecycle |
| `/fix-suggestions` | FixSuggestionsView | Remediation guides |
| `/reports` | ReportsView | Report generation |
| `/monitor` | MonitorView | Real-time attack monitoring (WebSocket) |
| `/system` | SystemView | User/role/system config |

## Adding a New Detector

1. Create a new file in `backend/app/services/detection/` extending `BaseDetector`
2. Implement `def scan(self, url: str, response_text: str, headers: dict) -> list[VulnFinding]`
3. Register the detector class in `DETECTORS_MAP` in `executor.py`

## Adding a New API Endpoint

1. Create/update handler in `backend/app/api/` with route decorators
2. Add router to `api/router.py`
3. Add Pydantic schemas in `backend/app/schemas/`
4. Add service logic in `backend/app/services/`
5. If new model needed: add to `backend/app/models/` and re-export from `__init__.py`

## CI Pipeline

GitHub Actions (`.github/workflows/ci.yml`) runs on push to `main`/`feature/*` and PRs to `main`:

- **Backend job**: `ruff check .` + `pytest -v` (uses SQLite in CI via `DATABASE_URL: sqlite:///./test.db`, `APP_ENV: test`)
- **Frontend job**: `npm run lint` (vue-tsc) + `npm run test:unit -- --run` + `npm run build`

Backend CI sets `SECRET_KEY=ci-test-secret-key-not-for-production` and `APP_ENV=test` to pass the secret key validator.

## Error Handling

Throw `BizError` subclasses in service/API code — they're caught by the global exception handler in `main.py` and returned as `{code, message, data}` JSON:
- `NotFoundError` → 404
- `UnauthorizedError` → 401
- `ForbiddenError` → 403
- `ConflictError` → 409
- `BizError("message", status_code=N)` → arbitrary HTTP status

## Language

The project UI, comments, error messages, and documentation are in Chinese (Simplified).
