# ADI for Antigravity

Control and automate your self-hosted [ADI](https://withadi.dev) platform directly from Antigravity — manage AI agents, supervised Hive services (`*.adi`), tasks, durable workflows, semantic knowledge bases, code indexes, and peer-to-peer fleet nodes.

## Prerequisites

Install ADI on macOS, Linux, or Windows from the [latest release](https://github.com/adi-family/mono/releases/latest) so the `adi-mono` CLI is on your `PATH` and the local control panel is reachable at `http://app.adi` (or its loopback address on Linux/Windows without DNS routing).

Verify your installation:

```bash
adi-mono status
```

## What's Included

### Skills

- **`/adi-platform`** — Check service health, bootstrap or restart the platform, inspect logs and events, register projects, configure `.adi` DNS, and run diagnostics (`adi-mono diagnose`).
- **`/adi-hive`** — Author and debug `.adi/hive.yaml` services (script or Docker runners), lease ports via `ports-manager.get(...)`, configure `*.adi` proxy routes and `idle_stop`, and inspect live Hive state via `/api/hive` and `/api/ports`.
- **`/adi-agents`** — Create, run, and monitor ADI agents, tasks, goals, durable TypeScript workflows, webhook/schedule triggers, Slack/Telegram channels, LLM backends, and MCP server definitions.
- **`/adi-memory`** — Search and maintain ADI knowledge bases, fact graphs, tree-sitter/semantic code indexes, shared SQLite databases, embedding backends, and encrypted secrets.
- **`/adi-fleet`** — Pair and manage remote ADI machines over the peer-to-peer iroh mesh (`*.n.adi`), grant or revoke service access, and manage shared credentials.

### Custom Agent

- **`adi-operator`** — Dedicated operator agent (usable as a primary agent or delegated subagent) for diagnosing platform issues, checking Hive routes, triaging agent runs and pending questions, and auditing workflows.

### Rules

- Enforces `adi-mono` (never legacy `adi`), prefers built-in `adi-mono <area> llm` help and `--json` output, routes persistent services through Hive with leased ports, protects ADI DNS from accidental restarts, and prevents secret leakage.

## Example Prompts

- *"Check the status of my ADI platform services and Hive routes."*
- *"List my ADI agents, recent runs, and any pending questions."*
- *"Add a new Hive service to `.adi/hive.yaml` with a leased port and `.adi` domain."*
- *"Search my ADI knowledge bases and code index for how auth tokens are refreshed."*
- *"Pair a new Linux node into my ADI fleet and grant it access to `app.adi`."*
