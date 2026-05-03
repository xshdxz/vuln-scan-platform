# Platform Phase 1 Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the runnable project foundation for the Web application vulnerability scanning and report management platform.

**Architecture:** Use a monorepo with `backend/` and `frontend/` as sibling applications. The backend is a Python + FastAPI service with layered packages for API, configuration, database, models, and services. The frontend is a Vue 3 + Vite + Element Plus admin application with a traditional sidebar layout and a health-check integration point.

**Tech Stack:** Python 3.11+, FastAPI, SQLAlchemy 2, Alembic, PyMySQL, pytest, httpx, Vue 3, TypeScript, Vite, Element Plus, Vue Router, Pinia, Axios, Vitest, MySQL.

---

## Scope Boundary

This plan implements only Phase 1 from the project planning document:

- Repository-level development metadata.
- Python + FastAPI backend foundation.
- Database and model foundation for users, roles, and audit logs.
- Vue 3 + Element Plus frontend foundation.
- Basic frontend-to-backend health integration.
- Root developer commands and verification workflow.

It does not implement asset management, scan execution, detection rules, vulnerability workflows, report generation, or dashboards beyond the first shell and health surface. Those modules should each get a separate implementation plan after this foundation is merged.

## Planned File Structure

```text
C:\Users\dengx\Desktop\one
├── README.md
├── docker-compose.yml
├── .env.example
├── backend
│   ├── .env.example
│   ├── pyproject.toml
│   ├── alembic.ini
│   ├── alembic
│   │   ├── env.py
│   │   └── versions
│   │       └── .gitkeep
│   ├── app
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── api
│   │   │   ├── __init__.py
│   │   │   ├── health.py
│   │   │   └── router.py
│   │   ├── core
│   │   │   ├── __init__.py
│   │   │   └── config.py
│   │   ├── db
│   │   │   ├── __init__.py
│   │   │   ├── base.py
│   │   │   └── session.py
│   │   └── models
│   │       ├── __init__.py
│   │       ├── audit.py
│   │       └── user.py
│   └── tests
│       ├── test_db_models.py
│       └── test_health.py
└── frontend
    ├── index.html
    ├── package.json
    ├── tsconfig.json
    ├── tsconfig.node.json
    ├── vite.config.ts
    ├── .env.example
    └── src
        ├── App.vue
        ├── main.ts
        ├── api
        │   └── http.ts
        ├── components
        │   └── layout
        │       └── AppShell.vue
        ├── router
        │   └── index.ts
        ├── stores
        │   └── app.ts
        ├── styles
        │   └── main.css
        ├── views
        │   └── DashboardView.vue
        └── tests
            ├── App.spec.ts
            └── AppShell.spec.ts
```

## Task 1: Backend Package And Configuration

**Files:**
- Create: `backend/pyproject.toml`
- Create: `backend/.env.example`
- Create: `backend/app/__init__.py`
- Create: `backend/app/core/__init__.py`
- Create: `backend/app/core/config.py`

- [ ] **Step 1: Create backend package metadata**

Write `backend/pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "vulnscan-platform-backend"
version = "0.1.0"
description = "Python + FastAPI backend for a Web vulnerability scanning and report management platform."
requires-python = ">=3.11"
dependencies = [
  "alembic>=1.13.2",
  "fastapi>=0.115.0",
  "httpx>=0.27.2",
  "pydantic-settings>=2.5.2",
  "pymysql>=1.1.1",
  "python-jose[cryptography]>=3.3.0",
  "sqlalchemy>=2.0.35",
  "uvicorn[standard]>=0.30.6"
]

[project.optional-dependencies]
dev = [
  "pytest>=8.3.3",
  "pytest-cov>=5.0.0",
  "ruff>=0.6.8"
]

[tool.setuptools.packages.find]
include = ["app*"]

[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["tests"]

[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]
```

- [ ] **Step 2: Create backend environment example**

Write `backend/.env.example`:

```env
APP_NAME=Web应用漏洞扫描与报告管理平台
APP_ENV=development
API_PREFIX=/api/v1
DATABASE_URL=mysql+pymysql://vulnscan:vulnscan@127.0.0.1:3306/vulnscan
SECRET_KEY=change-this-local-development-secret
ACCESS_TOKEN_EXPIRE_MINUTES=120
```

- [ ] **Step 3: Create package marker files**

Write `backend/app/__init__.py`:

```python
"""Backend application package."""
```

Write `backend/app/core/__init__.py`:

```python
"""Core backend configuration package."""
```

- [ ] **Step 4: Create settings object**

Write `backend/app/core/config.py`:

```python
from functools import lru_cache

from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = Field(default="Web应用漏洞扫描与报告管理平台")
    app_env: str = Field(default="development")
    api_prefix: str = Field(default="/api/v1")
    database_url: str = Field(
        default="mysql+pymysql://vulnscan:vulnscan@127.0.0.1:3306/vulnscan"
    )
    secret_key: str = Field(default="change-this-local-development-secret")
    access_token_expire_minutes: int = Field(default=120)

    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

- [ ] **Step 5: Install backend dependencies**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\backend
python -m venv .venv
.\.venv\Scripts\python -m pip install --upgrade pip
.\.venv\Scripts\python -m pip install -e ".[dev]"
```

Expected: packages install successfully and `vulnscan-platform-backend` is installed in editable mode.

- [ ] **Step 6: Commit**

```powershell
cd C:\Users\dengx\Desktop\one
git add backend/pyproject.toml backend/.env.example backend/app/__init__.py backend/app/core/__init__.py backend/app/core/config.py
git commit -m "chore: scaffold backend package configuration"
```

## Task 2: FastAPI Application And Health Endpoint

**Files:**
- Create: `backend/tests/test_health.py`
- Create: `backend/app/api/__init__.py`
- Create: `backend/app/api/health.py`
- Create: `backend/app/api/router.py`
- Create: `backend/app/main.py`

- [ ] **Step 1: Write the failing health test**

Write `backend/tests/test_health.py`:

```python
from fastapi.testclient import TestClient

from app.main import create_app


def test_health_endpoint_returns_service_status():
    client = TestClient(create_app())

    response = client.get("/api/v1/health")

    assert response.status_code == 200
    assert response.json() == {
        "status": "ok",
        "service": "Web应用漏洞扫描与报告管理平台",
        "version": "0.1.0",
    }
```

- [ ] **Step 2: Run the test to verify it fails**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\backend
.\.venv\Scripts\python -m pytest tests/test_health.py -v
```

Expected: FAIL with `ModuleNotFoundError: No module named 'app.main'`.

- [ ] **Step 3: Create API package marker**

Write `backend/app/api/__init__.py`:

```python
"""API route package."""
```

- [ ] **Step 4: Implement the health endpoint**

Write `backend/app/api/health.py`:

```python
from fastapi import APIRouter

from app.core.config import get_settings

router = APIRouter(tags=["health"])


@router.get("/health")
def health_check() -> dict[str, str]:
    settings = get_settings()
    return {
        "status": "ok",
        "service": settings.app_name,
        "version": "0.1.0",
    }
```

- [ ] **Step 5: Implement API router**

Write `backend/app/api/router.py`:

```python
from fastapi import APIRouter

from app.api.health import router as health_router

api_router = APIRouter()
api_router.include_router(health_router)
```

- [ ] **Step 6: Implement FastAPI app factory**

Write `backend/app/main.py`:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.api.router import api_router
from app.core.config import get_settings


def create_app() -> FastAPI:
    settings = get_settings()
    app = FastAPI(title=settings.app_name, version="0.1.0")

    app.add_middleware(
        CORSMiddleware,
        allow_origins=["http://localhost:5173", "http://127.0.0.1:5173"],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    app.include_router(api_router, prefix=settings.api_prefix)
    return app


app = create_app()
```

- [ ] **Step 7: Run the health test to verify it passes**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\backend
.\.venv\Scripts\python -m pytest tests/test_health.py -v
```

Expected: PASS.

- [ ] **Step 8: Manually run the API**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\backend
.\.venv\Scripts\python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Expected: `http://127.0.0.1:8000/api/v1/health` returns JSON with `status` equal to `ok`.

- [ ] **Step 9: Commit**

```powershell
cd C:\Users\dengx\Desktop\one
git add backend/app/api backend/app/main.py backend/tests/test_health.py
git commit -m "feat: add backend health endpoint"
```

## Task 3: Database Foundation And Audit Models

**Files:**
- Create: `backend/tests/test_db_models.py`
- Create: `backend/app/db/__init__.py`
- Create: `backend/app/db/base.py`
- Create: `backend/app/db/session.py`
- Create: `backend/app/models/__init__.py`
- Create: `backend/app/models/user.py`
- Create: `backend/app/models/audit.py`
- Create: `backend/alembic.ini`
- Create: `backend/alembic/env.py`
- Create: `backend/alembic/versions/.gitkeep`

- [ ] **Step 1: Write the failing model metadata test**

Write `backend/tests/test_db_models.py`:

```python
from app.db.base import Base
from app.models import OperationAudit, Role, User


def test_core_model_tables_are_registered():
    table_names = set(Base.metadata.tables.keys())

    assert {"users", "roles", "operation_audits"}.issubset(table_names)
    assert User.__tablename__ == "users"
    assert Role.__tablename__ == "roles"
    assert OperationAudit.__tablename__ == "operation_audits"
```

- [ ] **Step 2: Run the test to verify it fails**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\backend
.\.venv\Scripts\python -m pytest tests/test_db_models.py -v
```

Expected: FAIL with `ModuleNotFoundError: No module named 'app.db'`.

- [ ] **Step 3: Create database package**

Write `backend/app/db/__init__.py`:

```python
"""Database package."""
```

Write `backend/app/db/base.py`:

```python
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass
```

Write `backend/app/db/session.py`:

```python
from collections.abc import Generator

from sqlalchemy import create_engine
from sqlalchemy.orm import Session, sessionmaker

from app.core.config import get_settings

settings = get_settings()

engine = create_engine(settings.database_url, pool_pre_ping=True)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

- [ ] **Step 4: Create user and role models**

Write `backend/app/models/user.py`:

```python
from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, String, func
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.db.base import Base


class Role(Base):
    __tablename__ = "roles"

    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    code: Mapped[str] = mapped_column(String(64), unique=True, index=True)
    name: Mapped[str] = mapped_column(String(128))
    description: Mapped[str | None] = mapped_column(String(255), default=None)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )

    users: Mapped[list["User"]] = relationship(back_populates="role")


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    username: Mapped[str] = mapped_column(String(64), unique=True, index=True)
    password_hash: Mapped[str] = mapped_column(String(255))
    display_name: Mapped[str] = mapped_column(String(128))
    role_id: Mapped[int] = mapped_column(ForeignKey("roles.id"))
    is_active: Mapped[bool] = mapped_column(default=True)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )

    role: Mapped[Role] = relationship(back_populates="users")
```

- [ ] **Step 5: Create audit model**

Write `backend/app/models/audit.py`:

```python
from datetime import datetime

from sqlalchemy import DateTime, ForeignKey, String, Text, func
from sqlalchemy.orm import Mapped, mapped_column

from app.db.base import Base


class OperationAudit(Base):
    __tablename__ = "operation_audits"

    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    actor_id: Mapped[int | None] = mapped_column(ForeignKey("users.id"), nullable=True)
    action: Mapped[str] = mapped_column(String(128), index=True)
    target_type: Mapped[str] = mapped_column(String(128), index=True)
    target_id: Mapped[str | None] = mapped_column(String(128), default=None)
    detail: Mapped[str | None] = mapped_column(Text, default=None)
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
```

- [ ] **Step 6: Export models**

Write `backend/app/models/__init__.py`:

```python
from app.models.audit import OperationAudit
from app.models.user import Role, User

__all__ = ["OperationAudit", "Role", "User"]
```

- [ ] **Step 7: Run the model test to verify it passes**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\backend
.\.venv\Scripts\python -m pytest tests/test_db_models.py -v
```

Expected: PASS.

- [ ] **Step 8: Add Alembic configuration**

Write `backend/alembic.ini`:

```ini
[alembic]
script_location = alembic
prepend_sys_path = .
sqlalchemy.url = mysql+pymysql://vulnscan:vulnscan@127.0.0.1:3306/vulnscan

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console
qualname =

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

Write `backend/alembic/env.py`:

```python
from logging.config import fileConfig

from alembic import context
from sqlalchemy import engine_from_config, pool

from app import models  # noqa: F401
from app.core.config import get_settings
from app.db.base import Base

config = context.config

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

settings = get_settings()
config.set_main_option("sqlalchemy.url", settings.database_url)
target_metadata = Base.metadata


def run_migrations_offline() -> None:
    context.configure(
        url=settings.database_url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    connectable = engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(connection=connection, target_metadata=target_metadata)

        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

Write `backend/alembic/versions/.gitkeep` as an empty file.

- [ ] **Step 9: Run backend checks**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\backend
.\.venv\Scripts\python -m pytest -v
.\.venv\Scripts\python -m ruff check .
```

Expected: tests pass and Ruff reports no lint errors.

- [ ] **Step 10: Commit**

```powershell
cd C:\Users\dengx\Desktop\one
git add backend/app/db backend/app/models backend/alembic.ini backend/alembic backend/tests/test_db_models.py
git commit -m "feat: add backend database foundation"
```

## Task 4: Frontend Package And Vite Foundation

**Files:**
- Create: `frontend/package.json`
- Create: `frontend/index.html`
- Create: `frontend/tsconfig.json`
- Create: `frontend/tsconfig.node.json`
- Create: `frontend/vite.config.ts`
- Create: `frontend/.env.example`
- Create: `frontend/src/main.ts`
- Create: `frontend/src/App.vue`
- Create: `frontend/src/router/index.ts`
- Create: `frontend/src/stores/app.ts`
- Create: `frontend/src/styles/main.css`
- Create: `frontend/src/views/DashboardView.vue`
- Create: `frontend/src/tests/App.spec.ts`

- [ ] **Step 1: Create frontend package metadata**

Write `frontend/package.json`:

```json
{
  "name": "vulnscan-platform-frontend",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite --host 127.0.0.1 --port 5173",
    "build": "vue-tsc --noEmit && vite build",
    "preview": "vite preview --host 127.0.0.1 --port 4173",
    "test:unit": "vitest --environment jsdom",
    "lint": "vue-tsc --noEmit"
  },
  "dependencies": {
    "@element-plus/icons-vue": "^2.3.1",
    "axios": "^1.7.7",
    "echarts": "^5.5.1",
    "element-plus": "^2.8.4",
    "pinia": "^2.2.4",
    "vue": "^3.5.10",
    "vue-router": "^4.4.5"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.1.4",
    "@vue/test-utils": "^2.4.6",
    "jsdom": "^25.0.1",
    "typescript": "^5.6.2",
    "vite": "^5.4.8",
    "vitest": "^2.1.2",
    "vue-tsc": "^2.1.6"
  }
}
```

- [ ] **Step 2: Create Vite and TypeScript configuration**

Write `frontend/index.html`:

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Web 应用漏洞扫描与报告管理平台</title>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

Write `frontend/tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "strict": true,
    "jsx": "preserve",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,
    "types": ["vitest/globals"],
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src/**/*.ts", "src/**/*.vue"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

Write `frontend/tsconfig.node.json`:

```json
{
  "compilerOptions": {
    "composite": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "allowSyntheticDefaultImports": true
  },
  "include": ["vite.config.ts"]
}
```

Write `frontend/vite.config.ts`:

```ts
import { fileURLToPath, URL } from 'node:url'

import vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  },
  test: {
    globals: true,
    environment: 'jsdom'
  }
})
```

Write `frontend/.env.example`:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api/v1
```

- [ ] **Step 3: Write the failing App test**

Write `frontend/src/tests/App.spec.ts`:

```ts
import { mount } from '@vue/test-utils'
import { describe, expect, it } from 'vitest'

import App from '@/App.vue'

describe('App', () => {
  it('renders the platform name', () => {
    const wrapper = mount(App, {
      global: {
        stubs: ['RouterView']
      }
    })

    expect(wrapper.text()).toContain('Web 应用漏洞扫描与报告管理平台')
  })
})
```

- [ ] **Step 4: Install frontend dependencies**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\frontend
npm install
```

Expected: `node_modules/` and `package-lock.json` are created.

- [ ] **Step 5: Run the test to verify it fails**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\frontend
npm run test:unit -- --run src/tests/App.spec.ts
```

Expected: FAIL because `src/App.vue` does not exist.

- [ ] **Step 6: Create base Vue app files**

Write `frontend/src/main.ts`:

```ts
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'
import { createPinia } from 'pinia'
import { createApp } from 'vue'

import App from './App.vue'
import router from './router'
import './styles/main.css'

const app = createApp(App)

app.use(createPinia()).use(router).use(ElementPlus).mount('#app')
```

Write `frontend/src/App.vue`:

```vue
<template>
  <main class="app-root">
    <h1>Web 应用漏洞扫描与报告管理平台</h1>
    <RouterView />
  </main>
</template>
```

Write `frontend/src/router/index.ts`:

```ts
import { createRouter, createWebHistory } from 'vue-router'

import DashboardView from '@/views/DashboardView.vue'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      name: 'dashboard',
      component: DashboardView
    }
  ]
})

export default router
```

Write `frontend/src/stores/app.ts`:

```ts
import { defineStore } from 'pinia'

export const useAppStore = defineStore('app', {
  state: () => ({
    platformName: 'Web 应用漏洞扫描与报告管理平台'
  })
})
```

Write `frontend/src/styles/main.css`:

```css
:root {
  color: #1f2937;
  background: #f5f7fb;
  font-family:
    Inter, "Microsoft YaHei", "PingFang SC", "Helvetica Neue", Arial, sans-serif;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
}

.app-root {
  min-height: 100vh;
}
```

Write `frontend/src/views/DashboardView.vue`:

```vue
<template>
  <section class="dashboard-view">
    <p>平台基础骨架已启动。</p>
  </section>
</template>
```

- [ ] **Step 7: Run the App test to verify it passes**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\frontend
npm run test:unit -- --run src/tests/App.spec.ts
```

Expected: PASS.

- [ ] **Step 8: Commit**

```powershell
cd C:\Users\dengx\Desktop\one
git add frontend/package.json frontend/package-lock.json frontend/index.html frontend/tsconfig.json frontend/tsconfig.node.json frontend/vite.config.ts frontend/.env.example frontend/src
git commit -m "chore: scaffold frontend application"
```

## Task 5: Element Plus Admin Shell

**Files:**
- Create: `frontend/src/components/layout/AppShell.vue`
- Create: `frontend/src/tests/AppShell.spec.ts`
- Modify: `frontend/src/App.vue`
- Modify: `frontend/src/views/DashboardView.vue`

- [ ] **Step 1: Write the failing shell test**

Write `frontend/src/tests/AppShell.spec.ts`:

```ts
import { mount } from '@vue/test-utils'
import ElementPlus from 'element-plus'
import { describe, expect, it } from 'vitest'

import AppShell from '@/components/layout/AppShell.vue'

describe('AppShell', () => {
  it('renders the primary navigation modules', () => {
    const wrapper = mount(AppShell, {
      global: {
        plugins: [ElementPlus],
        stubs: ['RouterView']
      }
    })

    expect(wrapper.text()).toContain('仪表盘')
    expect(wrapper.text()).toContain('资产管理')
    expect(wrapper.text()).toContain('扫描任务')
    expect(wrapper.text()).toContain('漏洞管理')
    expect(wrapper.text()).toContain('报告管理')
    expect(wrapper.text()).toContain('系统管理')
  })
})
```

- [ ] **Step 2: Run the shell test to verify it fails**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\frontend
npm run test:unit -- --run src/tests/AppShell.spec.ts
```

Expected: FAIL because `AppShell.vue` does not exist.

- [ ] **Step 3: Implement admin shell**

Write `frontend/src/components/layout/AppShell.vue`:

```vue
<template>
  <el-container class="app-shell">
    <el-aside class="app-shell__aside" width="232px">
      <div class="app-shell__brand">漏洞扫描平台</div>
      <el-menu default-active="/" router class="app-shell__menu">
        <el-menu-item index="/">仪表盘</el-menu-item>
        <el-menu-item index="/assets">资产管理</el-menu-item>
        <el-menu-item index="/scan-tasks">扫描任务</el-menu-item>
        <el-menu-item index="/vulnerabilities">漏洞管理</el-menu-item>
        <el-menu-item index="/reports">报告管理</el-menu-item>
        <el-menu-item index="/system">系统管理</el-menu-item>
      </el-menu>
    </el-aside>

    <el-container>
      <el-header class="app-shell__header">
        <span>Web 应用漏洞扫描与报告管理平台</span>
        <span class="app-shell__user">安全管理员</span>
      </el-header>
      <el-main class="app-shell__main">
        <RouterView />
      </el-main>
    </el-container>
  </el-container>
</template>

<style scoped>
.app-shell {
  min-height: 100vh;
}

.app-shell__aside {
  background: #1f2937;
  color: #ffffff;
}

.app-shell__brand {
  height: 56px;
  display: flex;
  align-items: center;
  padding: 0 20px;
  font-weight: 700;
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
}

.app-shell__menu {
  border-right: 0;
}

.app-shell__header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #ffffff;
  border-bottom: 1px solid #e5e7eb;
  font-weight: 600;
}

.app-shell__user {
  color: #4b5563;
  font-size: 14px;
}

.app-shell__main {
  background: #f5f7fb;
}
</style>
```

- [ ] **Step 4: Mount shell from App**

Write `frontend/src/App.vue`:

```vue
<template>
  <AppShell />
</template>

<script setup lang="ts">
import AppShell from '@/components/layout/AppShell.vue'
</script>
```

- [ ] **Step 5: Create first dashboard content**

Write `frontend/src/views/DashboardView.vue`:

```vue
<template>
  <section class="dashboard-view">
    <h1>仪表盘</h1>
    <div class="dashboard-view__grid">
      <article class="metric-card">
        <span class="metric-card__label">资产总数</span>
        <strong>0</strong>
      </article>
      <article class="metric-card">
        <span class="metric-card__label">待确认漏洞</span>
        <strong>0</strong>
      </article>
      <article class="metric-card">
        <span class="metric-card__label">运行中任务</span>
        <strong>0</strong>
      </article>
      <article class="metric-card">
        <span class="metric-card__label">整改率</span>
        <strong>0%</strong>
      </article>
    </div>
  </section>
</template>

<style scoped>
.dashboard-view h1 {
  margin: 0 0 16px;
  font-size: 22px;
}

.dashboard-view__grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(160px, 1fr));
  gap: 16px;
}

.metric-card {
  min-height: 108px;
  padding: 18px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  background: #ffffff;
}

.metric-card__label {
  display: block;
  color: #6b7280;
  font-size: 14px;
  margin-bottom: 10px;
}

.metric-card strong {
  font-size: 28px;
}
</style>
```

- [ ] **Step 6: Run frontend tests**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\frontend
npm run test:unit -- --run
npm run build
```

Expected: unit tests pass and production build succeeds.

- [ ] **Step 7: Commit**

```powershell
cd C:\Users\dengx\Desktop\one
git add frontend/src
git commit -m "feat: add frontend admin shell"
```

## Task 6: Frontend Health API Integration

**Files:**
- Create: `frontend/src/api/http.ts`
- Modify: `frontend/src/views/DashboardView.vue`
- Modify: `frontend/src/tests/App.spec.ts`

- [ ] **Step 1: Update App test for health section**

Write `frontend/src/tests/App.spec.ts`:

```ts
import { mount } from '@vue/test-utils'
import ElementPlus from 'element-plus'
import { describe, expect, it } from 'vitest'

import App from '@/App.vue'

describe('App', () => {
  it('renders the platform shell and dashboard health area', () => {
    const wrapper = mount(App, {
      global: {
        plugins: [ElementPlus],
        stubs: ['RouterView']
      }
    })

    expect(wrapper.text()).toContain('Web 应用漏洞扫描与报告管理平台')
    expect(wrapper.text()).toContain('仪表盘')
  })
})
```

- [ ] **Step 2: Create HTTP client**

Write `frontend/src/api/http.ts`:

```ts
import axios from 'axios'

export interface HealthResponse {
  status: string
  service: string
  version: string
}

const apiBaseUrl = import.meta.env.VITE_API_BASE_URL ?? 'http://127.0.0.1:8000/api/v1'

export const http = axios.create({
  baseURL: apiBaseUrl,
  timeout: 8000
})

export async function fetchHealth(): Promise<HealthResponse> {
  const response = await http.get<HealthResponse>('/health')
  return response.data
}
```

- [ ] **Step 3: Add health card to dashboard**

Write `frontend/src/views/DashboardView.vue`:

```vue
<template>
  <section class="dashboard-view">
    <h1>仪表盘</h1>
    <div class="dashboard-view__grid">
      <article class="metric-card">
        <span class="metric-card__label">资产总数</span>
        <strong>0</strong>
      </article>
      <article class="metric-card">
        <span class="metric-card__label">待确认漏洞</span>
        <strong>0</strong>
      </article>
      <article class="metric-card">
        <span class="metric-card__label">运行中任务</span>
        <strong>0</strong>
      </article>
      <article class="metric-card">
        <span class="metric-card__label">整改率</span>
        <strong>0%</strong>
      </article>
    </div>

    <article class="health-card">
      <div>
        <span class="metric-card__label">后端服务</span>
        <strong>{{ healthLabel }}</strong>
      </div>
      <el-button type="primary" @click="loadHealth">刷新状态</el-button>
    </article>
  </section>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'

import { fetchHealth, type HealthResponse } from '@/api/http'

const health = ref<HealthResponse | null>(null)
const healthError = ref('')

const healthLabel = computed(() => {
  if (health.value?.status === 'ok') {
    return `${health.value.service} ${health.value.version}`
  }

  return healthError.value || '等待检测'
})

async function loadHealth() {
  try {
    healthError.value = ''
    health.value = await fetchHealth()
  } catch {
    health.value = null
    healthError.value = '后端服务未连接'
  }
}

onMounted(loadHealth)
</script>

<style scoped>
.dashboard-view h1 {
  margin: 0 0 16px;
  font-size: 22px;
}

.dashboard-view__grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(160px, 1fr));
  gap: 16px;
}

.metric-card,
.health-card {
  padding: 18px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  background: #ffffff;
}

.metric-card {
  min-height: 108px;
}

.health-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 16px;
}

.metric-card__label {
  display: block;
  color: #6b7280;
  font-size: 14px;
  margin-bottom: 10px;
}

.metric-card strong,
.health-card strong {
  font-size: 22px;
}
</style>
```

- [ ] **Step 4: Run frontend verification**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\frontend
npm run test:unit -- --run
npm run build
```

Expected: unit tests pass and production build succeeds.

- [ ] **Step 5: Commit**

```powershell
cd C:\Users\dengx\Desktop\one
git add frontend/src
git commit -m "feat: connect dashboard to health api"
```

## Task 7: Root Development Documentation And MySQL Service

**Files:**
- Create: `README.md`
- Create: `.env.example`
- Create: `docker-compose.yml`

- [ ] **Step 1: Create root environment example**

Write `.env.example`:

```env
MYSQL_DATABASE=vulnscan
MYSQL_USER=vulnscan
MYSQL_PASSWORD=vulnscan
MYSQL_ROOT_PASSWORD=vulnscan-root
```

- [ ] **Step 2: Create MySQL compose service**

Write `docker-compose.yml`:

```yaml
services:
  mysql:
    image: mysql:8.4
    container_name: vulnscan-mysql
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE:-vulnscan}
      MYSQL_USER: ${MYSQL_USER:-vulnscan}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:-vulnscan}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-vulnscan-root}
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci

volumes:
  mysql-data:
```

- [ ] **Step 3: Create README**

Write `README.md`:

````markdown
# Web 应用漏洞扫描与报告管理平台

这是一个面向毕业设计验收、同时保留企业项目可用性的 Web 应用漏洞扫描与报告管理平台。

## 技术栈

- 前端：Vue 3、TypeScript、Vite、Element Plus、ECharts
- 后端：Python、FastAPI、SQLAlchemy、Alembic
- 数据库：MySQL

## 目录

```text
backend/   Python + FastAPI 后端
frontend/  Vue 3 + Element Plus 前端
docs/      规划书和实施计划
```

## 本地启动

启动 MySQL：

```powershell
docker compose up -d mysql
```

启动后端：

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python -m pip install -e ".[dev]"
.\.venv\Scripts\python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

启动前端：

```powershell
cd frontend
npm install
npm run dev
```

## 验证

后端：

```powershell
cd backend
.\.venv\Scripts\python -m pytest -v
.\.venv\Scripts\python -m ruff check .
```

前端：

```powershell
cd frontend
npm run test:unit -- --run
npm run build
```

## 文档

- 项目规划书：`docs/superpowers/specs/2026-05-03-web-vulnerability-scanner-platform-design.md`
- 第一阶段实施计划：`docs/superpowers/plans/2026-05-03-platform-phase-1-foundation.md`
````

- [ ] **Step 4: Run root Git status check**

Run:

```powershell
cd C:\Users\dengx\Desktop\one
git status --short
```

Expected: `README.md`, `.env.example`, and `docker-compose.yml` are untracked or modified before commit.

- [ ] **Step 5: Commit**

```powershell
cd C:\Users\dengx\Desktop\one
git add README.md .env.example docker-compose.yml
git commit -m "docs: add local development guide"
```

## Task 8: Full Phase 1 Verification

**Files:**
- Modify: `task_plan.md`
- Modify: `progress.md`
- Modify: `findings.md`

- [ ] **Step 1: Run backend verification**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\backend
.\.venv\Scripts\python -m pytest -v
.\.venv\Scripts\python -m ruff check .
```

Expected: all backend tests pass and Ruff reports no errors.

- [ ] **Step 2: Run frontend verification**

Run:

```powershell
cd C:\Users\dengx\Desktop\one\frontend
npm run test:unit -- --run
npm run build
```

Expected: all frontend tests pass and the Vite build completes successfully.

- [ ] **Step 3: Run both development servers for manual smoke test**

Terminal 1:

```powershell
cd C:\Users\dengx\Desktop\one\backend
.\.venv\Scripts\python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Terminal 2:

```powershell
cd C:\Users\dengx\Desktop\one\frontend
npm run dev
```

Expected:

- `http://127.0.0.1:8000/api/v1/health` returns `{"status":"ok",...}`.
- `http://127.0.0.1:5173/` opens the admin shell.
- The dashboard health card shows backend service information when the backend is running.

- [ ] **Step 4: Record implementation progress**

Append to `progress.md`:

```markdown
- Phase 1 foundation implemented: backend FastAPI health endpoint, database model foundation, frontend Vue/Element Plus shell, health integration, and local development docs.
- Verification completed: backend pytest and Ruff passed; frontend unit tests and build passed.
```

Append to `task_plan.md` under current status:

```markdown
- 阶段 10：实现第一阶段项目基础骨架 - complete
```

- [ ] **Step 5: Commit final Phase 1 status**

```powershell
cd C:\Users\dengx\Desktop\one
git add task_plan.md progress.md findings.md
git commit -m "docs: record phase 1 foundation completion"
```

- [ ] **Step 6: Inspect final Git status**

Run:

```powershell
cd C:\Users\dengx\Desktop\one
git status --short --ignored
git log --oneline --decorate -8
```

Expected: no uncommitted tracked changes; `.superpowers/` remains ignored.

## Self-Review Notes

- Spec coverage: this plan covers project foundation, backend Python + FastAPI setup, MySQL-ready configuration, database model foundation, frontend Vue 3 + Element Plus shell, health integration, developer documentation, and Git commit cadence.
- Scope fit: asset management, scan task management, detection engine, vulnerability workflow, report management, and dashboard charts are intentionally outside this Phase 1 plan and should be covered by follow-up plans.
- Type consistency: backend app factory is `create_app()`, health endpoint path is `/api/v1/health`, frontend API function is `fetchHealth()`, and the health response shape is `{ status, service, version }` throughout.
