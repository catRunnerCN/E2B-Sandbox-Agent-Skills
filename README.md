# E2B Docs -> Codex Skills

This repository packages E2B official developer docs into reusable Codex skills.

It includes one master controller skill for routing and multiple domain skills for focused execution.

## Included Skills

| Skill | Purpose |
|---|---|
| `e2b-master-controller` | Top-level router for all E2B requests |
| `e2b-quickstart` | First-time setup and bootstrap workflows |
| `e2b-sandbox-runtime` | Sandbox lifecycle, networking, security, runtime config |
| `e2b-command-execution` | Command execution, streaming, background jobs, PTY |
| `e2b-filesystem-operations` | Upload/download/read/write/watch filesystem tasks |
| `e2b-code-interpreter` | Analysis workflows, charts, language runtime selection |
| `e2b-template-builder` | Custom template/image build and maintenance |
| `e2b-mcp-integration` | MCP quickstart, custom servers, custom templates |
| `e2b-cli-operations` | CLI authentication and operational command flows |
| `e2b-agent-integrations` | Agent framework integrations and E2B use cases |
| `e2b-platform-administration` | API keys, billing, BYOC, support, migration controls |
| `e2b-troubleshooting` | Failure diagnosis and targeted remediation |

## Repository Layout

```text
skills/
  e2b-master-controller/
  e2b-quickstart/
  e2b-sandbox-runtime/
  e2b-command-execution/
  e2b-filesystem-operations/
  e2b-code-interpreter/
  e2b-template-builder/
  e2b-mcp-integration/
  e2b-cli-operations/
  e2b-agent-integrations/
  e2b-platform-administration/
  e2b-troubleshooting/
```

Each skill contains:
- `SKILL.md`: trigger conditions + workflow instructions
- `references/`: targeted doc maps for progressive loading
- `agents/openai.yaml`: UI metadata

## Recommended Usage

1. Start with `e2b-master-controller`.
2. Let it route to the best specialized skill.
3. Chain one secondary skill only when the request truly spans domains.

## Install Into Codex Skills Directory

```bash
mkdir -p ~/.codex/skills
cp -R skills/e2b-* ~/.codex/skills/
```

## Validate Skills

```bash
for d in skills/e2b-*; do
  python3 $CODEX_HOME/skills/.system/skill-creator/scripts/quick_validate.py "$d"
done
```

## Source Coverage

The skills are mapped from official E2B docs in this repo, including:
- Quickstart
- Sandbox
- Commands
- Filesystem
- Code Interpreting
- Templates
- MCP
- CLI
- Agents
- Troubleshooting
- Platform/Admin pages (`api-key`, `billing`, `byoc`, `support`, `migration`)
