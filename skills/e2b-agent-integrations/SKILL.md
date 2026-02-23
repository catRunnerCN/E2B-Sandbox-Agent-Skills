---
name: e2b-agent-integrations
description: Integrate E2B with coding and autonomous agent frameworks. Use when Codex needs framework-specific setup for Codex, Claude Code, Amp, OpenClaw, OpenCode, or related agent workflows, and when implementing documented E2B use cases like coding agents, CI/CD, and computer-use systems.
---

# E2B Agent Integrations

## Overview
Use this skill for framework-specific E2B integration patterns in agent systems.

## Workflow
1. Identify target agent stack and use-case type.
2. Load the matching framework doc from `references/doc-map.md`.
3. Implement minimal integration first, then add platform-specific features.
4. Validate agent sandbox access with one deterministic task.
5. Extend with use-case patterns only after base integration works.

## Integration Rules
- Prefer official framework guides over inferred glue code.
- Keep integration boundaries clear between agent orchestration and sandbox execution.
- Reuse documented examples before introducing custom abstractions.

## References
Use `references/doc-map.md`.
