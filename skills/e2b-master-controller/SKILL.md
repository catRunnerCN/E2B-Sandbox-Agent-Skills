---
name: e2b-master-controller
description: Route E2B requests to the correct specialized skill. Use as the default entry point when requests are broad, ambiguous, cross-domain, or when Codex needs to decide whether to use quickstart, sandbox runtime, commands, filesystem, code interpreter, templates, MCP, CLI, agent integrations, platform admin, or troubleshooting skills.
---

# E2B Master Controller

## Overview
Use this skill as the top-level router for all E2B-related requests.

## Routing Workflow
1. Classify user intent by task goal, not by keyword alone.
2. Select the single best primary skill from `references/skill-routing-map.md`.
3. Execute the primary skill workflow first.
4. If needed, chain one secondary skill for adjacent concerns.
5. Keep responses cohesive and avoid loading unrelated skill references.

## Routing Rules
- Prefer one primary skill per turn.
- Use secondary skills only when the request explicitly spans domains.
- If intent is unclear, start with `e2b-quickstart` for foundational setup.
- If the user reports failure symptoms, prefer `e2b-troubleshooting` first.
- If the request is account, billing, key, or BYOC related, route to `e2b-platform-administration`.

## Multi-Skill Chaining
1. Pick primary skill for main deliverable.
2. Pull exactly one secondary skill for blockers or side requirements.
3. Return a single integrated result instead of fragmented outputs.

## References
Use `references/skill-routing-map.md` as the routing source of truth.
