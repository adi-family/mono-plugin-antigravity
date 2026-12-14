# ADI Platform Rules

Follow these conventions whenever operating or configuring an ADI installation:

- **Always use `adi-mono`, never plain `adi`.** Machines with an older generation installed may still have a legacy `adi` binary on `PATH` with a different command surface.
- **Query the binary's built-in LLM help before guessing flags.** Every major area exposes `adi-mono <area> llm` (written specifically for LLMs) as well as `adi-mono <area> <command> --help`.
- **Prefer `--json` when scripting or inspecting output.** Check `--help` to confirm the command supports `--json`; use it instead of scraping human-readable tables.
- **Be explicit about `--flavor`.** Omit `--flavor` (or `ADI_FLAVOR`) to target the default `release` install; pass `--flavor dev` only when intentionally targeting a dev install.
- **Put long-running services in Hive.** Declare managed services in `.adi/hive.yaml` with a `proxy.host` (`<name>.adi`) and leased ports (`ports-manager.get('<project>/<service>', 'http')`) instead of hardcoded ports or detached shell processes.
- **Never restart ADI DNS (`adi-dns`) unless explicitly asked.** `adi-mono restart` intentionally leaves DNS untouched.
- **Keep secrets out of chat and files.** Use `adi-mono secrets read NAME` only when piping directly into a process or variable, never echo secret values into logs, code, or responses. Note that `adi-mono secrets set NAME [VALUE]` takes `VALUE` as a positional argument or stdin (not `--value`).
- **`events emit` takes a string payload**, not a raw JSON object, both on the CLI and over `POST /api/events/emit`.
