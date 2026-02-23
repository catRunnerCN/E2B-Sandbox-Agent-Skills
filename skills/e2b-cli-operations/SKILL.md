---
name: e2b-cli-operations
description: Operate E2B through CLI workflows. Use when Codex needs to authenticate CLI, create or connect sandboxes, execute commands, list running environments, and automate common operational workflows through terminal-first tooling.
---

# E2B CLI Operations

## Overview
Use this skill for command-line management of E2B environments.

## Workflow
1. Authenticate CLI context first.
2. Choose operation mode: create, connect, exec, list, or shutdown.
3. Apply the exact command pattern from `references/doc-map.md`.
4. Confirm command result and report concrete sandbox identifiers.
5. Escalate to runtime or troubleshooting skills for deeper issues.

## CLI Rules
- Authenticate before mutating operations.
- Return exact CLI commands used in reproducible order.
- Prefer idempotent listing/inspection before destructive shutdown.

## References
Use `references/doc-map.md`.
