# Docker 从入门到实践 — 练习仓库

> ⚠️ **声明**：本仓库由 **AI（Claude Code）辅助生成**，代码用于个人 Docker 学习练习，不用于生产环境。

## 学习路线

基于 [yeasy/docker_practice](https://github.com/yeasy/docker_practice) 教程，理论结合实践，从 Dockerfile 逐步过渡到 Docker Compose 多服务编排。

---

## 项目清单

### 1. a第一章 — Dockerfile 入门
最简单的 Dockerfile 练习：`FROM`、`COPY`、`RUN`、`CMD`。
- hello-docker：构建 nginx 静态页面
- mynginx：用 RUN 修改 nginx 默认页面

### 2. copy-lab — COPY 指令实验
| 实验 | 知识点 |
|------|--------|
| exp1 | 单文件复制 + 重命名 |
| exp2 | 通配符 `*.json` `src/*.js` |
| exp3 | 目录复制：复制内容，不含目录本身 |
| exp4 | `.dockerignore` 排除文件 |
| exp5 | 缓存策略：先 COPY 依赖 → 再 COPY 代码 |

> 理论来源：[yeasy/docker_practice 第7章 Dockerfile 指令详解](https://github.com/yeasy/docker_practice/tree/master/07_dockerfile)

### 3. practice-project — FastAPI Todo 应用

完整流程：Dockerfile → 优化 → docker-compose。

| 来源 | 说明 |
|------|------|
| 原始项目 | [ttor/fastapi-todo](https://github.com/ttor/fastapi-todo) |
| 技术栈 | FastAPI + Jinja2 + HTMX + SQLite |
| 许可证 | 见原仓库 LICENSE |

### 4. compose-project-a — Node.js + PostgreSQL（进行中）

| 来源 | 说明 |
|------|------|
| 原始项目 | [stevansehn/node-posgresql-api](https://github.com/stevansehn/node-posgresql-api) |
| 技术栈 | Node.js + Express + Sequelize + PostgreSQL |
| 练习目标 | 多服务 Compose 编排（Node + PostgreSQL） |

### 5. compose-project-b — Go + HTMX 记事本（待做）

| 来源 | 说明 |
|------|------|
| 原始项目 | [emarifer/go-htmx-demo](https://github.com/emarifer/go-htmx-demo) |
| 技术栈 | Go + HTMX + SQLite + Tailwind CSS |
| 练习目标 | Go 多阶段构建（golang → alpine） |

### 6. compose-project-c — Go + Gin 书架管理（待做）

| 来源 | 说明 |
|------|------|
| 原始项目 | [ericdahl/bookshelf](https://github.com/ericdahl/bookshelf) |
| 技术栈 | Go + Gin + SQLite + Vanilla JS |
| 练习目标 | Go 应用完整 Dockerfile + Compose 方案 |

---

## 学习方法

1. 每个项目目录下都有对应的 `Dockerfile` 和/或 `docker-compose.yml`
2. 部分目录保留了 `Dockerfile.bak` / `docker-compose.yml.bak` 作为原作者参考答案
3. 建议先自己手写，再对比原作者的写法
4. 所有操作在 Claude Code 辅助下完成

---

## 免责声明

- 本仓库的 Docker 配置为**学习练习用途**，未经生产环境验证
- 各练习项目的源代码版权归原作者所有，详见各项目内的许可证文件
- AI 生成的代码可能存在错误或安全隐患，使用前请自行审查
