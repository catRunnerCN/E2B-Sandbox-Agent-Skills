---
name: e2b-quickstart
description: Bootstrap and first-run setup for E2B SDK projects. Use when Codex needs to start a new E2B integration, install dependencies, connect an LLM, upload or download initial files, install custom packages, or choose an official quickstart path before deeper sandbox work.
---

# E2B Quickstart

## Overview
Use this skill to get a project from zero to a working E2B sandbox flow with minimal setup friction.

## Workflow
1. Read `references/doc-map.md` and choose the smallest guide that matches the user request.
2. Implement the basic connection flow first, then add optional LLM or file operations.
3. Keep the first runnable example minimal: create or connect sandbox, run one command, return output.
4. Add package installation and file transfer only after the base flow works.
5. If the request becomes operational or billing related, hand off to `e2b-platform-administration`.

## Implementation Rules
- Prefer official quickstart patterns over custom bootstrapping.
- Keep examples copy-paste friendly and runnable.
- State required environment variables explicitly.
- Validate the first run with one deterministic command.

## References
Load only the specific page needed from `references/doc-map.md`.
