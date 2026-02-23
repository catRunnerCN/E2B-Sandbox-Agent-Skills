# E2B Skill Routing Map

## Primary Routing
- Onboarding, first integration, basic setup: `e2b-quickstart`
- Sandbox lifecycle, networking, security, runtime config: `e2b-sandbox-runtime`
- Command run patterns, streaming, background jobs, PTY: `e2b-command-execution`
- Upload/download/read/write/watch files in sandbox: `e2b-filesystem-operations`
- Data analysis, charting, language runtimes, interpreter contexts: `e2b-code-interpreter`
- Custom template/image authoring, build, cache, tags, migration: `e2b-template-builder`
- MCP server setup and MCP template integration: `e2b-mcp-integration`
- CLI auth/create/connect/exec/list/shutdown workflows: `e2b-cli-operations`
- Framework integrations and use-cases for coding agents and CI/CD: `e2b-agent-integrations`
- API keys, billing, BYOC, support, migration governance: `e2b-platform-administration`
- Errors, install failures, startup/build incidents, diagnosis: `e2b-troubleshooting`

## Common Secondary Skill Pairings
- `e2b-quickstart` + `e2b-filesystem-operations`
- `e2b-sandbox-runtime` + `e2b-command-execution`
- `e2b-template-builder` + `e2b-troubleshooting`
- `e2b-agent-integrations` + `e2b-mcp-integration`
- `e2b-code-interpreter` + `e2b-command-execution`

## Tie-Breakers
- Problem statement includes explicit error logs: choose `e2b-troubleshooting`.
- Request includes policy/account/credit/key changes: choose `e2b-platform-administration`.
- Request is "how do I start": choose `e2b-quickstart`.
