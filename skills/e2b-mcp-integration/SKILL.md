---
name: e2b-mcp-integration
description: Integrate E2B with MCP servers and templates. Use when Codex needs to set up MCP quickstart flows, configure available/custom servers, build custom MCP templates, and implement MCP-backed tool execution patterns in sandboxed environments.
---

# E2B MCP Integration

## Overview
Use this skill to implement and operate MCP workflows on E2B.

## Workflow
1. Determine whether the task is MCP setup, server configuration, template customization, or usage example replication.
2. Load the matching MCP reference page from `references/doc-map.md`.
3. Implement minimal MCP connection first, then expand to custom servers/templates.
4. Validate tool invocation path with one deterministic MCP call.
5. If the issue is runtime-level (network/access), hand off to sandbox runtime docs.

## MCP Rules
- Start from official quickstart path before customization.
- Keep server configuration explicit and auditable.
- Separate server setup from business logic code.

## References
Use `references/doc-map.md`.
