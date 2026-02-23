---
name: e2b-sandbox-runtime
description: Configure and operate E2B sandboxes at runtime. Use when Codex needs to create or connect sandboxes, configure networking and access, set environment variables, manage lifecycle and persistence, inspect metadata or metrics, and implement secure runtime controls.
---

# E2B Sandbox Runtime

## Overview
Use this skill for core sandbox lifecycle and runtime behavior.

## Workflow
1. Identify whether the user needs sandbox creation, connection, inspection, or hardening.
2. Load only the relevant runtime doc from `references/doc-map.md`.
3. Apply lifecycle settings first, then network and access controls.
4. Add persistence, metadata, and observability after runtime behavior is stable.
5. Document any security-sensitive changes (SSH, domain, internet, tunneling).

## Runtime Priorities
- Security and least privilege first.
- Deterministic startup and shutdown behavior.
- Explicit persistence strategy.
- Observable lifecycle events and metrics.

## References
Use `references/doc-map.md` as the index for sandbox topics.
