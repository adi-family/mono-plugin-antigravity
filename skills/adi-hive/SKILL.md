---
name: adi-hive
description: >-
  Declare, configure, inspect, and troubleshoot ADI Hive services in
  .adi/hive.yaml, lease ports with ports-manager, configure *.adi proxy routes
  and Docker/script runners, and query /api/hive, /api/ports, and /api/dashboards.
  Use when adding a supervised local service, exposing a *.adi domain, or
  debugging Hive routing or port allocation.
compatibility: Requires a running local ADI instance (app.adi).
---

# ADI Hive, Ports, and Dashboards

Hive is ADI's loopback reverse proxy (`*.adi`) and process supervisor. Hive, Ports, and Dashboards have **no CLI subcommand** (`adi-mono hive` does not exist) — they are configured via `hive.yaml` and queried/controlled through the local control panel API at `http://app.adi/api/*`.

## Inspect Live Hive State

```bash
# View all active Hive routes, targets, and process states
curl -sS http://app.adi/api/hive | jq .

# View leased ports
curl -sS http://app.adi/api/ports | jq .
```

## Declaring a Service in `.adi/hive.yaml`

Place project services in `<project-root>/.adi/hive.yaml` (imported globally and namespaced as `<project>/<service>`). Global services live in `~/.adi/mono/hive/hive.yaml`.

### Script Runner Example

```yaml
services:
  api:
    proxy:
      host: myproj.adi
      path: /api            # optional; longest prefix wins on shared host
    rollout:
      recreate:
        ports:
          http: bash`ports-manager.get('myproj/api', 'http')`
    runner:
      script:
        run: bun run src/server.ts --port $PORT
        working_dir: .
    environment:
      static:
        NODE_ENV: development
    start: on-demand        # default when proxy.host is set; use 'always' for daemons
    restart: on-failure     # always | on-failure (default) | no
    idle_stop: 1h           # on-demand only (e.g. 30m, 1h, 90s)
    stop_grace: 30s         # SIGTERM -> SIGKILL grace window
```

### Docker Runner Example

```yaml
services:
  search:
    proxy:
      host: search.adi
    rollout:
      recreate:
        ports:
          http: bash`ports-manager.get('myproj/search', 'http')`
    runner:
      docker:
        image: meilisearch/meilisearch:v1.10
        ports:
          http: 7700
        volumes:
          - ./data:/meili_data
        environment:
          MEILI_MASTER_KEY: super-secret
        pull: missing
```

## Key Rules & Pitfalls

1. **Always lease ports** with `ports-manager.get('<project>/<service>', 'http')` and pass `$PORT` (or `{{ runtime.port.http }}`) to the process. Never hardcode port numbers.
2. **Exactly one runner per service**: declare either `runner.script` or `runner.docker`, never both and never neither (otherwise Hive logs an error and skips the service).
3. **`working_dir` is relative to the project root** for `.adi/hive.yaml` files imported into the global Hive.
4. **Verify through the front door**: after adding or editing a service, curl `http://<host>.adi/...` rather than only `127.0.0.1:<port>` to confirm DNS + proxy routing + on-demand wake work end to end.
5. **Triggers vs. Hive**: use Hive when something must serve HTTP requests on a stable address; use `adi-mono triggers` when something reacts to webhooks, schedules, or platform events without needing a hostname.
