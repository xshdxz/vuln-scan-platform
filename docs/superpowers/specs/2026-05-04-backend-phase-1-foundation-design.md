# Phase 1 后端基础层设计

生成日期：2026-05-04  
适用项目：Web 应用漏洞扫描与报告管理平台  
设计范围：后端 Phase 1 基础层  
设计目标：在不提前实现资产、扫描、漏洞、报告业务的前提下，搭建可运行、可测试、可迁移、可扩展的后端基础骨架，为后续 Phase 2/3/4 提供稳定底座。

## 1. 设计结论

本期后端采用“共享基础层 + 领域模块”的混合结构。

- 共享基础层负责应用装配、配置管理、数据库连接、依赖注入、统一数据模型基类和迁移能力。
- 领域模块按 `system`、`assets`、`scan_tasks`、`vulnerabilities`、`reports` 划分。
- Phase 1 仅实现 `system` 领域中的用户、角色、审计日志，以及全局健康检查。
- `assets`、`scan_tasks`、`vulnerabilities`、`reports` 只预留结构，不实现业务接口。

这样设计的核心原因有两个：

1. 当前阶段先把后端底座做稳，保证服务启动、数据库演进、基础模型和测试链路成立。
2. 后续实现 2/3/4 模块时，直接沿现有分层扩展，不需要重做目录结构、数据库组织方式或应用装配。

## 2. 本期范围与边界

### 2.1 本期实现范围

- FastAPI 应用入口与路由装配。
- 基于环境变量的配置管理。
- MySQL 作为主数据库接入。
- SQLite 作为测试兜底数据库。
- SQLAlchemy 2 同步 ORM 基础设施。
- Alembic 迁移配置与首个基础迁移。
- `roles`、`users`、`operation_audits` 三张核心表。
- `GET /api/v1/health` 健康检查接口。
- 基础测试：配置测试、模型注册测试、健康检查测试。

### 2.2 本期明确不实现

- 登录、登出、JWT 鉴权流程。
- 当前用户接口、角色鉴权装饰器、权限校验策略。
- 资产管理、候选资产入库。
- 扫描任务创建、执行、取消、日志。
- 漏洞检测、漏洞状态流转、分派、复测。
- 报告生成、模板管理、导出。
- 后台任务队列、缓存、消息队列。

### 2.3 预留但不暴露的能力

- `assets` 模块目录与路由挂载位。
- `scan_tasks` 模块目录与路由挂载位。
- `vulnerabilities` 模块目录与路由挂载位。
- `reports` 模块目录与路由挂载位。

本期只预留结构，不提供空实现接口，不返回占位数据，也不暴露 `501` 接口。

## 3. 总体架构

### 3.1 分层原则

后端采用统一分层，职责边界如下：

- `main.py`
  负责创建 FastAPI 应用、装配中间件、挂载总路由。
- `api`
  负责顶层依赖、公共 API 装配和跨模块共享的接口层能力。
- `core`
  负责配置、安全相关基础工具和环境规则。
- `db`
  负责 SQLAlchemy Base、数据库引擎、会话工厂和初始化能力。
- `models`
  负责 ORM 数据模型定义，按业务领域拆分子目录。
- `schemas`
  负责请求和响应模型，避免 API 与 ORM 直接耦合。
- `services`
  负责业务逻辑编排，后续资产、扫描、漏洞模块都在这里扩展。
- `modules`
  负责按领域组织路由，每个领域自带自己的 `router.py`。

### 3.2 推荐目录结构

```text
backend/
├── alembic/
├── app/
│   ├── main.py
│   ├── api/
│   │   ├── deps.py
│   │   └── router.py
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   ├── db/
│   │   ├── base.py
│   │   ├── session.py
│   │   └── init_db.py
│   ├── models/
│   │   ├── system/
│   │   ├── assets/
│   │   ├── scan_tasks/
│   │   ├── vulnerabilities/
│   │   └── reports/
│   ├── schemas/
│   │   ├── common.py
│   │   ├── system/
│   │   ├── assets/
│   │   ├── scan_tasks/
│   │   ├── vulnerabilities/
│   │   └── reports/
│   ├── services/
│   │   ├── system/
│   │   ├── assets/
│   │   ├── scan_tasks/
│   │   ├── vulnerabilities/
│   │   └── reports/
│   └── modules/
│       ├── system/router.py
│       ├── assets/router.py
│       ├── scan_tasks/router.py
│       ├── vulnerabilities/router.py
│       └── reports/router.py
└── tests/
```

### 3.3 模块挂载原则

- 总路由只负责注册模块顺序，不承载具体业务逻辑。
- `system` 模块在 Phase 1 中先承接健康检查和基础系统能力。
- 其他模块只创建包和路由文件挂载位，不注册未实现业务接口。

## 4. 配置与运行环境设计

### 4.1 配置来源

配置统一通过 `pydantic-settings` 从环境变量读取，支持 `.env` 文件。

关键配置包括：

- `APP_NAME`
- `APP_ENV`
- `API_PREFIX`
- `DATABASE_URL`
- `SECRET_KEY`
- `ACCESS_TOKEN_EXPIRE_MINUTES`

### 4.2 数据库策略

- 开发和未来正式部署默认使用 MySQL。
- 测试默认允许切换到 SQLite。
- ORM 与业务代码不写死数据库厂商特性，尽量保持模型可跨 MySQL/SQLite 运行。

### 4.3 环境安全规则

- 在 `development` 和 `test` 环境允许使用本地默认开发密钥。
- 在非开发环境禁止使用默认密钥，应用启动阶段直接报错失败。

这样做可以在不增加鉴权复杂度的前提下，先把基础安全门槛建立起来。

## 5. 数据模型设计

Phase 1 只创建 3 张核心表，全部属于 `system` 基础域。

### 5.1 角色表 `roles`

用途：承接固定四角色体系，为后续 RBAC 扩展提供落点。

建议字段：

- `id`
- `code`
- `name`
- `description`
- `created_at`
- `updated_at`

说明：

- `code` 用于程序内部引用，例如 `system_admin`、`security_admin`。
- `name` 用于页面展示。
- 当前只支持固定角色，不实现动态权限矩阵。

### 5.2 用户表 `users`

用途：承接基础登录主体和责任归属主体。

建议字段：

- `id`
- `username`
- `password_hash`
- `display_name`
- `role_id`
- `is_active`
- `created_at`
- `updated_at`

说明：

- `role_id` 关联 `roles.id`。
- 本期不引入邮箱、手机号、头像、最近登录时间等附加字段。
- `password_hash` 先作为存储位保留，本期不落完整登录流程。

### 5.3 审计日志表 `operation_audits`

用途：记录关键操作的可追踪痕迹。

建议字段：

- `id`
- `actor_id`
- `action`
- `target_type`
- `target_id`
- `detail`
- `created_at`

说明：

- `actor_id` 可为空，兼容系统级动作或未登录动作。
- `action` 记录行为类型，例如 `create_scan_task`、`confirm_vulnerability`。
- `target_type` 用于标识目标资源类型，例如 `scan_task`、`vulnerability`。
- `detail` 用于保存文本化的补充描述。

本期先实现审计数据结构，不实现完整审计写入中间件。

## 6. API 设计

### 6.1 本期接口

本期仅暴露一个接口：

- `GET /api/v1/health`

### 6.2 返回目标

该接口应至少返回以下信息：

- `status`
- `service`
- `version`
- `environment`
- `database`

建议示例：

```json
{
  "status": "ok",
  "service": "Web 应用漏洞扫描与报告管理平台",
  "version": "0.1.0",
  "environment": "development",
  "database": "up"
}
```

### 6.3 健康检查语义

- `status` 表示应用整体状态。
- `database` 表示数据库连通性摘要，值可为 `up` 或 `down`。
- 不返回数据库连接串、表结构、异常堆栈等敏感内容。

### 6.4 未实现模块的处理策略

- `assets`、`scan_tasks`、`vulnerabilities`、`reports` 不暴露接口。
- 顶层路由层只保留未来注册顺序，不给前端造成“已可用”的误导。

## 7. 数据迁移策略

### 7.1 Alembic 作用

Alembic 负责数据库结构演进，保证后端模型变更可被可靠迁移。

### 7.2 首个迁移范围

首个迁移仅创建以下三张表：

- `roles`
- `users`
- `operation_audits`

### 7.3 后续迁移原则

- 资产模块单独新增迁移。
- 扫描任务模块单独新增迁移。
- 漏洞模块单独新增迁移。
- 报告模块单独新增迁移。

这样可以让数据库演进轨迹与系统模块演进保持一致。

## 8. 错误处理与稳定性设计

### 8.1 配置错误

配置层错误属于阻断性错误，例如：

- 非开发环境仍使用默认密钥。
- 必填数据库配置缺失。

这类错误在应用启动阶段直接失败，避免服务带病启动。

### 8.2 数据库错误

- 数据库不可达不应导致每次健康检查都抛出未处理异常。
- 健康检查应返回可读状态，让前端或开发者快速判断故障位置。

### 8.3 模块未实现状态

- 不注册未完成模块的业务接口。
- 不返回伪成功响应。
- 不通过占位控制器模拟未来业务。

## 9. 测试策略

Phase 1 测试目标不是覆盖复杂业务，而是证明基础骨架可信可用。

### 9.1 配置测试

验证：

- 开发环境允许默认本地密钥。
- 非开发环境拒绝默认本地密钥。

### 9.2 模型注册测试

验证：

- `roles`
- `users`
- `operation_audits`

三张表被正确注册进 SQLAlchemy metadata。

### 9.3 健康检查测试

验证：

- `/api/v1/health` 返回 200。
- 返回体结构符合约定。
- 服务名、版本号、环境字段可正确读取。

### 9.4 测试数据库策略

- 测试默认允许使用 SQLite。
- 这样即使本机没有启动 MySQL，也能完成基础测试验证。

## 10. 后续升级路径

### 10.1 升级到资产管理

在现有结构中补充：

- `models/assets`
- `schemas/assets`
- `services/assets`
- `modules/assets/router.py`

并新增资产、候选资产、标签、部门等模型和 CRUD 接口。

### 10.2 升级到扫描任务

在现有结构中补充：

- 任务表、目标表、策略表、日志表
- 扫描状态流转服务
- 扫描任务接口与日志查询接口

### 10.3 升级到漏洞管理

在现有结构中补充：

- 漏洞表、证据表、状态历史表
- 漏洞确认、分派、复测、关闭等服务
- 漏洞列表、详情、状态流转接口

### 10.4 升级到报告管理

在现有结构中补充：

- 报告、模板、版本模型
- 报告聚合与导出服务
- 报告预览与下载接口

## 11. 实施完成标准

当以下条件成立时，可认为 Phase 1 后端基础层实现完成：

- FastAPI 服务可正常启动。
- 配置系统可从环境变量加载并校验关键规则。
- MySQL 可作为主数据库连接。
- SQLite 可作为测试兜底数据库运行。
- Alembic 可生成并执行基础迁移。
- `roles`、`users`、`operation_audits` 三张表可被正确创建。
- `GET /api/v1/health` 可返回服务与数据库状态。
- 配置测试、模型测试、健康检查测试通过。

## 12. 推荐实现顺序

1. 搭建 `backend` 包结构与依赖定义。
2. 实现配置层与数据库层。
3. 建立 `system` 基础模型。
4. 接入 Alembic 并创建首个迁移。
5. 实现健康检查接口。
6. 补齐测试。
7. 预留后续模块目录和路由挂载位。

以上顺序保证每一步都有可验证产出，并且不会提前进入资产、扫描或漏洞业务实现。
