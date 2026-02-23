---
name: e2b-code-interpreter
description: Build code-interpreting workflows on E2B sandboxes. Use when Codex needs to run data analysis code, generate charts, stream execution results, manage interpreter contexts, or choose supported language runtimes for notebook-like and agentic analysis tasks.
---

# E2B Code Interpreter

## Overview
Use this skill for analysis-style code execution, chart generation, and language/runtime decisions.

## Workflow
1. Identify target task: analysis, visualization, streaming, or language selection.
2. Open the minimal interpreter guide from `references/doc-map.md`.
3. Set up execution context, then run a small validation snippet.
4. Scale to full analysis job with output artifacts and reproducibility notes.
5. If package/runtime gaps appear, coordinate with quickstart package install docs.

## Analysis Rules
- Prefer reproducible scripts over ad hoc commands.
- State interpreter language explicitly.
- Save generated charts/files with stable paths.
- Use streaming for long-running analyses.

## References
Use `references/doc-map.md`.
