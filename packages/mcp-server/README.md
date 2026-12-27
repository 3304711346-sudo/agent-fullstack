# packages/mcp-server

自研 MCP Server（`job-kit`，W6 搭建），基于官方 MCP Python SDK（FastMCP）。

计划暴露的工具：
- `search_question_bank`：面试题库检索（复用「灯下刷题本」数据）
- `parse_jd`：JD 文本 → 结构化岗位要求
- `get_my_resume`：读取结构化简历

支持 stdio 启动，可接入 Claude Code（`.mcp.json`）与项目 A 的 LangGraph（`langchain-mcp-adapters`）。
