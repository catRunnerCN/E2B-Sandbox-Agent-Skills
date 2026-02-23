---
name: e2b-filesystem-operations
description: Manage files inside E2B sandboxes. Use when Codex needs to upload, download, read, write, inspect, or watch files and directories in sandbox storage, including file-sync workflows between local context and sandbox runtime.
---

# E2B Filesystem Operations

## Overview
Use this skill for deterministic file I/O workflows in E2B sandboxes.

## Workflow
1. Determine operation type: transfer, content edit, metadata inspect, or watch.
2. Load only the matching reference page from `references/doc-map.md`.
3. Perform idempotent file operations with explicit target paths.
4. Verify content or metadata after write/transfer operations.
5. For continuous workflows, use watch semantics and clear change handling.

## File Operation Rules
- Normalize paths before read/write.
- Prefer explicit overwrite/append intent.
- Return artifact paths after uploads/downloads.
- Validate critical files after transfer.

## References
See `references/doc-map.md`.
