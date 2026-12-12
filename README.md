# Bid-AgentMate

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/HUAN2022A/Bid-AgentMate)](https://github.com/HUAN2022A/Bid-AgentMate/releases/tag/v0.1.0)

技术标书智能编写平台 —— 将 [bid-skills](https://github.com/HUAN2022A/bid-skills)（AI 编程助手 Skill 家族）升级为数据库与显式状态机驱动的独立 Web 软件产品。

> 设计文档（v0.2 定稿，涵盖产品边界、数据模型与 30 项架构决策）见 [DESIGN.md](DESIGN.md)。

![Bid-AgentMate 展示界面](docs/showcase/screen-v1.png)

## 一句话定位

输入招标文件（`.docx` / `.pdf`），通过**招标解析 → 大纲人工确认 → 逐章起草 → 自查修复 → 规范导出**闭环，输出逐点响应评分标准、有真实企业素材支撑、排版规范的技术标书 `.docx` 终稿。

## 核心特性

- **状态机驱动与强制人工确认**：`created → parsing → outline_pending → outline_confirmed → drafting → draft_done → checking → exported`，大纲未经确认不可进入起草，大纲变更自动标记受影响章节 `needs_review`。
- **招标文件深度解析**：自动提取评分点（技术/商务/价格/资质）、★ 号实质性要求与目录结构要求，生成评分点覆盖对照表。
- **标书工作台与实时润色（Copilot）**：基于 TipTap + Markdown 双向转换编辑器，支持流式 AI 润色、技术模拟评分、逻辑谬误检查与一键修复闭环。
- **真实企业素材库与快照追溯**：统一管理企业案例、人员、资质与专利卡片，项目引用时自动留存快照，避免无根据编造。
- **OpenAI 兼容协议与内网部署**：支持云端 LLM API 或客户内网 vLLM / Ollama 部署，支持 Docker Compose 私有化部署。

## 产品演示（v0.1.0 Release）

全部演示录屏已托管至 [v0.1.0 Release Assets](https://github.com/HUAN2022A/Bid-AgentMate/releases/tag/v0.1.0)（避免大体积视频拖慢 Git 克隆）：

| 演示场景 | 录屏下载 |
| --- | --- |
| 工作台总览（Cockpit） | [demo-cockpit.webm](https://github.com/HUAN2022A/Bid-AgentMate/releases/download/v0.1.0/demo-cockpit.webm) |
| 评分点覆盖热力图（Coverage Heatmap） | [demo-coverage-heatmap.webm](https://github.com/HUAN2022A/Bid-AgentMate/releases/download/v0.1.0/demo-coverage-heatmap.webm) |
| 标书工作台对战大屏（Battle Screen） | [demo-battle-screen.webm](https://github.com/HUAN2022A/Bid-AgentMate/releases/download/v0.1.0/demo-battle-screen.webm) |
| AI 副驾驶交互（Copilot Demo） | [copilot-demo.webm](https://github.com/HUAN2022A/Bid-AgentMate/releases/download/v0.1.0/copilot-demo.webm) |
| 流式润色生成（Copilot Streaming） | [demo-copilot-streaming.webm](https://github.com/HUAN2022A/Bid-AgentMate/releases/download/v0.1.0/demo-copilot-streaming.webm) |

## 项目结构

```text
Bid-AgentMate/
├── backend/                # FastAPI 后端（Python + SQLAlchemy 2.0 + Alembic）
│   ├── app/
│   │   ├── api/            # REST & SSE 路由（认证、章节、工作台、Copilot、导出）
│   │   ├── core/           # 配置（pydantic-settings）、OpenAI 兼容 LLM 封装
│   │   ├── models/         # SQLAlchemy 数据模型
│   │   └── services/       # 状态机、解析、起草、自查与导出服务
│   ├── scripts/            # 从 bid-skills 移植的 extract / check / export 核心脚本
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/               # 前端（React 19 + TypeScript + Vite + Ant Design + TipTap）
├── docs/                   # 界面截图与展示资料
├── tools/                  # 联调与冒烟脚本
└── DESIGN.md               # 完整产品与架构设计文档
```

## 快速启动

### 1. 启动后端

```bash
cd backend
python -m venv ../.venv
# Windows: ../.venv/Scripts/python -m pip install -r requirements.txt
# Linux/macOS: ../.venv/bin/python -m pip install -r requirements.txt  (如非 Windows 请忽略 pywin32)

cp .env.example .env   # 本地演示可设 SYNC_TASKS=true + sqlite，免 Redis/PostgreSQL
uvicorn app.main:app --reload
```

### 2. 启动前端

```bash
cd frontend
npm ci
npm run dev            # 默认监听 http://localhost:5173，/api 代理到 8000
```

生产构建：`npm run build` 后可由 FastAPI 同源托管 `frontend/dist`。

> 本地开发默认演示账号：`admin / admin123`（可在 `.env` 修改，生产部署前务必更换）。

## 实施路线

- **阶段 1**：脚本层服务化（extract / check / export 封装为 FastAPI 接口，打通上传招标文件 → 自动解析 → 导出报告闭环）
- **阶段 2**：LLM 编排与工作台闭环（评分点拆解、逐章起草、技术模拟评分、检查修复与 `.docx` 表格渲染导出）
- **阶段 3**：多租户协作与权限治理（多用户分权、审计日志与对象存储接入）

## License

[MIT License](LICENSE)
