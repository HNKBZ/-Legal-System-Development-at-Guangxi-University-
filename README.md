# 广西大学法律系统开发

本项目为广西大学法律系统开发项目，采用前后端分离架构，前端与后端代码统一存放于本仓库。

## 目录结构

```
.
├── frontend/      # 前端代码
├── backend/       # 后端代码
├── database/      # 数据库脚本（建表、初始化数据、迁移）
├── docs/          # 需求、设计、接口文档与答辩材料
├── .gitignore
└── README.md
```

## 技术栈

- 前端：待补充（如 Vue 3 / React + Vite）
- 后端：待补充（如 Spring Boot / Node.js）
- 数据库：待补充（如 MySQL）

## 快速开始

### 前端

```bash
cd frontend
# 安装依赖并启动，命令待技术栈确定后补充
```

### 后端

```bash
cd backend
# 启动命令待技术栈确定后补充
```

### 数据库

1. 在 `database/` 下维护建表与初始化 SQL 脚本。
2. 按脚本编号顺序执行（如 `01_schema.sql`、`02_init_data.sql`）。

## 分支与提交规范

- 主分支：`main`（保持可运行，不直接提交）
- 功能分支：`feature/<模块>-<功能>`，如 `feature/backend-user-login`
- 修复分支：`fix/<问题简述>`
- 提交信息：`<类型>: <简述>`，类型包括 `feat` / `fix` / `docs` / `refactor` / `test` / `chore`

## 协作说明

- 前后端负责人分别维护 `frontend/` 与 `backend/`，通过 Pull Request 合并到 `main`。
- 接口变更需同步更新 `docs/` 下的接口文档。
- 请勿提交 `.env`、密钥、数据库密码等敏感信息。

## 成员

| 姓名 | 角色 | 负责模块 |
| ---- | ---- | -------- |
|      |      |          |
