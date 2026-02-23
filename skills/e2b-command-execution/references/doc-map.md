# E2B Command Execution Doc Map

## Primary Entry
- `commands.mdx`: command execution entry and API surface.

## Execution Modes
- `commands/streaming.mdx`: stream command output in real time.
- `commands/background.mdx`: run detached or long-running jobs.
- `sandbox/pty.mdx`: interactive terminal/PTY behavior.

## Supporting Runtime Context
- `sandbox/connect.mdx`: attach execution to existing sandbox.
- `sandbox/rate-limits.mdx`: avoid throttling surprises on command-heavy workloads.
