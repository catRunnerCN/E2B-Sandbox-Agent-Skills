---
name: e2b-platform-administration
description: Handle E2B account and platform administration tasks. Use when Codex needs to configure API keys, manage billing and usage controls, set up BYOC infrastructure, route support-related actions, or apply migration guidance for platform version transitions.
---

# E2B Platform Administration

## Overview
Use this skill for non-feature platform operations that affect account, infrastructure, and rollout safety.

## Workflow
1. Classify request as credentials, billing, BYOC, support, or migration.
2. Open the matching page from `references/doc-map.md`.
3. Apply the smallest safe administrative change.
4. Confirm side effects on running sandboxes or deployment workflows.
5. Document required follow-up (rotation, alerts, rollout checks).

## Admin Rules
- Treat credential and billing updates as sensitive operations.
- Prefer reversible changes and staged rollout.
- Use migration docs before changing major-version behavior.

## References
Use `references/doc-map.md`.
