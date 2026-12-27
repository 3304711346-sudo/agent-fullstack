# agent-fullstack

李闯的 Agent 全栈作品集仓库：2027 春招 Agent / AI 应用开发实习方向的 10 周学习与两个上线项目（2026.12.26 – 2027.02.28）。

## 目录

| 路径 | 内容 |
|---|---|
| `apps/api` | FastAPI 后端（手写 Agent Loop → LangGraph、RAG、工具、评测接入） |
| `apps/web` | React + TypeScript + Vite 前端（流式对话、工具卡片、审批卡片） |
| `packages/mcp-server` | 自研 MCP Server（job-kit：题库检索 / JD 解析 / 简历读取） |
| `evals` | 评测集、评测脚本与评测报告 |
| `notes` | 摸底、读后笔记、实验记录、每日复盘 |
| `scripts` | 小工具脚本（CLI、压测等） |

## 计划中的两个项目

- **项目 A · 求职 Agent 工作台**：简历 / JD 解析 → 混合检索 RAG 带引用 → 匹配分析、简历改写（人工审批）、模拟面试 → LangGraph + MCP + 评测 + 公网部署
- **项目 B · 多 Agent 数据分析 Copilot**：CSV / SQLite → NL2SQL → 安全沙箱执行 → 校验反思自修复 → 图表与报告

## 技术栈（计划）

- 前端：React 19 · TypeScript · Vite · Tailwind CSS · shadcn/ui
- 后端：Python 3.12（uv 管理）· FastAPI · pydantic v2 · SQLModel · PostgreSQL + pgvector · Redis · SSE
- Agent：手写 Agent Loop（Function Calling / ReAct）· LangGraph（StateGraph / PostgresSaver / interrupt）· MCP（FastMCP）
- 模型与观测：DeepSeek API（备选 Qwen / 智谱）· Langfuse · RAGAS 指标
- 部署：Docker Compose · Caddy · GitHub Actions CI

## 进度

- [x] W0 Day1 启动：环境 + 仓库 + 摸底 + 读 Building Effective Agents
- [ ] W0 Day2 调通 DeepSeek 流式问答 CLI
- [ ] W1 FastAPI + SSE + 结构化输出
- [ ] W2 手写 Agent Loop + ReAct + 记忆 + 可靠性
- [ ] W3 React + TS 流式对话界面
- [ ] W4 项目 A 骨架（认证 / 数据模型 / 会话持久化 / Compose）
- [ ] W5 RAG 与工具化
- [ ] W6 LangGraph + 人工审批 + MCP Server
- [ ] W7 评测 + 可观测 + 上线
- [ ] W8 项目 B 多 Agent 数据分析
- [ ] W9 简历 / 作品集 / 投递清单

## 相关文档

- 主计划：桌面《学习计划_Agent全栈方向_2027春招》
- 执行手册：桌面《学习计划_Agent全栈方向_详细执行版_2027春招》
- 资源清单：桌面《Agent全栈_学习资源清单.md》
