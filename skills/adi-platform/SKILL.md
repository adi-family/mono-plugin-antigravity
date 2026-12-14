---
name: adi-platform
description: >-
  Manage the self-hosted ADI platform lifecycle, health, DNS, projects, logs,
  events, updates, and diagnostics using adi-mono and the local app.adi API.
  Use when the user asks to check ADI status, start or restart services, debug
  platform health, register projects, inspect logs/events, or run diagnostics.
compatibility: Requires the adi-mono CLI installed locally.
---

# ADI Platform Operations

Use `adi-mono` (never legacy `adi`) for all platform operations. When you need exact flags for any area, run `adi-mono <area> llm` or `adi-mono <area> <subcommand> --help`.

## Core Lifecycle Commands

```bash
# Check live status across all ADI services
adi-mono status

# Bootstrap every service that is not already running (safe & idempotent; never restarts running services)
adi-mono up

# Enable / disable all ADI services
adi-mono enable
adi-mono disable

# Restart all running services EXCEPT DNS (safe supervisor bounce)
adi-mono restart

# Check which install flavor is targeted (release by default, or --flavor dev)
adi-mono flavor
```

## Front Door & Health Verification

- Control panel UI: `http://app.adi` (or loopback `http://127.0.0.1:<port>` on Linux/Windows without DNS routing).
- Verify front-door health:
  ```bash
  curl -sS http://app.adi/api/health
  ```
- Inspect or repair `.adi` DNS routing:
  ```bash
  adi-mono dns --help
  # On Linux when enabling *.adi on port 80:
  adi-mono dns install-route
  ```
  Never restart `adi-dns` unless the user explicitly asks to.

## Projects, Logs, Events & Diagnostics

- **Projects** (`~/.adi/mono/projects`):
  ```bash
  adi-mono projects list
  adi-mono projects add --help
  adi-mono projects show <project-id>
  adi-mono projects workspace --help
  adi-mono projects hook --help
  ```
- **Logs & Event Bus**:
  ```bash
  adi-mono logs --help
  adi-mono events --help
  ```
  Note: `adi-mono events emit` and `POST http://app.adi/api/events/emit` expect a **string** payload, not a JSON object.
- **Diagnostics & Updates**:
  ```bash
  # Collect a shareable diagnostic archive of versions, services, routes, ports, logs, and crash reports
  adi-mono diagnose --help

  # Check for or install an ADI app bundle update
  adi-mono update --help
  ```

## Where Local Data Lives

All ADI state lives locally under `~/.adi` (`%USERPROFILE%\.adi` on Windows):
- `~/.adi/mono/projects/` — project manifests and per-project resources
- `~/.adi/mono/sessions/` — agent run transcripts
- `~/.adi/mono/db/` — global and per-project SQLite databases
- `~/.adi/mono/knowledge/`, `~/.adi/mono/facts/`, `~/.adi/mono/secrets/`
