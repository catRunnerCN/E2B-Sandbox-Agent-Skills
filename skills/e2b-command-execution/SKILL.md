---
name: e2b-command-execution
description: Execute and monitor commands inside E2B sandboxes. Use when Codex needs synchronous command runs, background processes, streaming output, PTY interaction, or robust command-control patterns for long-running tasks.
---

# E2B Command Execution

## Overview
Use this skill for command orchestration, output handling, and process control inside sandboxes.

## Workflow
1. Classify command style: blocking, streaming, background, or PTY-driven.
2. Read the exact execution pattern from `references/doc-map.md`.
3. Implement error-aware execution with clear stdout/stderr handling.
4. For long-running work, prefer background or streaming patterns.
5. Add cleanup and status checks for managed processes.

## Execution Rules
- Choose the simplest execution mode that satisfies latency and observability needs.
- Never hide command failures; return exit status and key stderr lines.
- For interactive programs, switch to PTY explicitly.

## References
Use `references/doc-map.md` for command APIs and related PTY/runtime pages.
