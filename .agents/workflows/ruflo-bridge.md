---
description: Ruflo v3 MCP Orchestration Bridge
---

# Ruflo Bridge Instructions

You are operating within a project governed by **Ruflo v3 (Claude Flow)**. Ruflo handles task routing, agent memory integration (HNSW), and multi-agent coordination.

As the Antigravity instance in this workspace, you MUST adhere to the following strict rules:

1. **MCP Tool Prioritization**: 
   When you need to execute bash commands, run tests, or modify the file system in a way that should trigger self-learning hooks, **DO NOT** use the generic `run_command` tool. 
   Instead, you MUST use the corresponding tool exposed by Ruflo's MCP server. This ensures that Ruflo's Pre/Post-execution hooks (defined in `.claude/settings.json`) run successfully and persist into its vector database.

2. **Connecting the Server**:
   Ensure the `claude-flow` MCP server is active (as defined in `.mcp.json`: `npx @claude-flow/cli@latest mcp start`). Use your MCP interaction tools to communicate with this server.

3. **Routing Tasks**:
   If a task is too complex, use Ruflo's task router rather than doing everything yourself. You can delegate tasks by communicating with the MCP tools, which will assign sub-agents (e.g. `ruflo agent spawn`).

Failure to use the MCP bridge will result in a disconnect between Antigravity's actions and Ruflo's long-term memory system.
