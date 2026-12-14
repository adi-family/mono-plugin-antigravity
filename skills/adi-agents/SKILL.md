---
name: adi-agents
description: >-
  Create, run, monitor, and coordinate ADI agents, tasks, goals, durable
  TypeScript workflows, triggers, channels (Slack/Telegram), LLM backends, and
  MCP server registrations via adi-mono. Use when managing ADI agent runs,
  answering pending agent questions, editing task trees, or running workflows.
compatibility: Requires the adi-mono CLI installed locally.
---

# ADI Agents, Tasks, Workflows & Triggers

Use `adi-mono <area> llm` to inspect the full LLM-oriented reference for any area below before constructing complex invocations.

## Agents & Runs

```bash
# List agent definitions and recent runs
adi-mono agents list
adi-mono agents runs

# Inspect or save an agent definition (attach backends via --backend, MCP via --mcp)
adi-mono agents show <agent-id>
adi-mono agents save --help

# Launch or stop an agent
adi-mono agents run <agent-id>
adi-mono agents stop --help

# Triage pending human questions and conversation awaits
adi-mono agents questions
adi-mono agents answer --help
adi-mono agents awaits --help

# Concurrency limits and spawn policy (observe vs enforce)
adi-mono agents limit --help
adi-mono agents spawn-policy --help
```

## Tasks & Goals

```bash
adi-mono tasks list
adi-mono tasks add --help
adi-mono tasks show <task-id>
adi-mono tasks edit <task-id> --help
adi-mono tasks complete <task-id> --help   # validates --result / --result-file against required schema
adi-mono tasks reopen <task-id>

adi-mono goals --help
```

## Durable Workflows & Triggers

- **Workflows** (checkpointed TypeScript workflows):
  ```bash
  adi-mono workflows list
  adi-mono workflows show <workflow>
  adi-mono workflows run <workflow>        # works even if schedule/event triggers are disabled
  adi-mono workflows runs
  adi-mono workflows rewind --help         # discard journal after a step to re-execute cleanly
  adi-mono workflows enable <workflow>
  adi-mono workflows disable <workflow>
  ```
- **Triggers** (webhooks, schedules, event handlers):
  ```bash
  adi-mono triggers llm
  adi-mono triggers --help
  ```
  If migrating a legacy inline webhook secret, use `adi-mono triggers migrate-hook-secret`.

## Backends, Tools, MCP & Channels

- **LLM backends** (ordered failover & rate-limit holds): `adi-mono llm --help`
- **User CLI tools** (sh/ts scripts exposed to agents): `adi-mono tools --help`
- **MCP servers** (TOML definitions under `~/.adi/mono/mcp`, attached via `agents save --mcp <id>`): `adi-mono mcp --help`
- **Channels** (Slack / Telegram routing via `adi-app`): `adi-mono channels --help`
- **Apps marketplace**: `adi-mono marketplace --help` (note: installing does not auto-start; run `adi-mono marketplace start` to launch)
