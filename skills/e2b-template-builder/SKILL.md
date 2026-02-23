---
name: e2b-template-builder
description: Design, build, and maintain E2B custom templates. Use when Codex needs to define template images, optimize build and caching behavior, configure users/workdir/start commands, manage tags and naming, handle private registries, and migrate template implementations across versions.
---

# E2B Template Builder

## Overview
Use this skill for custom image/template authoring and production-ready template operations.

## Workflow
1. Start from template quickstart and define template goal and runtime contract.
2. Load only relevant build or configuration references from `references/doc-map.md`.
3. Implement template definition, base image choices, and startup behavior.
4. Add build reliability features: caching, logging, and error handling.
5. Validate with at least one concrete template example.

## Template Rules
- Keep template definitions explicit and versioned.
- Optimize for reproducible builds before optimization complexity.
- Document required private registry or auth assumptions.
- Use migration guide when upgrading legacy templates.

## References
Use `references/doc-map.md`.
