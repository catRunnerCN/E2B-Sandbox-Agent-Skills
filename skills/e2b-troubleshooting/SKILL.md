---
name: e2b-troubleshooting
description: Diagnose and resolve E2B integration failures. Use when Codex needs to investigate build errors, package install failures, connectivity issues, template startup problems, or other runtime anomalies using official troubleshooting guides and targeted remediation steps.
---

# E2B Troubleshooting

## Overview
Use this skill to drive a structured debugging workflow anchored in official E2B issue guides.

## Workflow
1. Capture failure signature: command, error text, stage, and environment.
2. Match the signature to the nearest guide in `references/doc-map.md`.
3. Apply the documented fix with minimal unrelated changes.
4. Re-run the failing step and confirm regression is removed.
5. If unresolved, escalate with precise reproduction details and logs.

## Troubleshooting Rules
- Reproduce before changing configuration.
- Change one variable at a time.
- Keep a short incident record: symptom, root cause, fix, verification.

## References
Use `references/doc-map.md`.
