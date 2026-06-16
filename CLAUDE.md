# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Tauri 2 desktop app — a control center for AI agents running on the local machine. A Rust backend spawns/monitors agent processes, embeds their web UIs and interactive terminals, drives an LLM "Manager Agent" that controls everything via natural language, and exposes Cloudflare Tunnel / Caddy publishing. Frontend is React 19 + TypeScript + Vite + Tailwind v4, rendered in the system WebView.

## Commands

```bash
# First-time setup (two separate npm projects)
npm install && npm install --prefix frontend

# Run the full app: compiles Rust, starts Vite on :1420, opens the window.
# The Vite dev server is auto-started by Tauri's beforeDevCommand — don't run it separately.
npm run dev

# Frontend in isolation (browser only, no Tauri backend)
npm run frontend:dev
npm run frontend:build          # runs `tsc -b` then vite build — use this as the TS typecheck

# Lint frontend
cd frontend && npm run lint

# Rust backend (from repo root, no cd needed)
cargo build   --manifest-path src-tauri/Cargo.toml
cargo check   --manifest-path src-tauri/Cargo.toml
cargo clippy  --manifest-path src-tauri/Cargo.toml

# Production build (see macOS caveat below)
npm run build
```

There is **no automated test suite** (no Rust `#[test]`, no vitest/jest) — don't invent test commands.

### Toolchain gotchas

- **Rust ≥ 1.85 is required** (dependencies use the `edition2024` Cargo feature; older Rust fails at dependency-parse time).
- Dev server port is **1420** (`strictPort`), not Vite's usual 5173.
- `bundle.targets` in `src-tauri/tauri.conf.json` is `["nsis"]` (**Windows-only** installer). `npm run build` won't emit a macOS `.app`/`.dmg`; use `npm run tauri build -- --bundles app,dmg`. Releases are produced by `.github/workflows/release.yml` on `v*` tags via `tauri-action` with a per-OS `--target`.

## Architecture

### Backend: one module per feature domain

`src-tauri/src/lib.rs` is the spine — it registers **every** `#[tauri::command]` in one `invoke_handler!` macro and `.manage()`s three shared state stores. `main.rs` just calls `run()`. To add a backend capability: write a `#[tauri::command]` fn in the relevant module, then add its name to the `invoke_handler!` list in `lib.rs`, then call it from the frontend with `invoke('command_name', { args })`. Command names are snake_case.

| Module | Responsibility |
|--------|----------------|
| `agent.rs` | Core data types (`AgentConfig`, `AgentState`, `AgentStatus`, `LogEntry`) and the `AgentStore` (managed state) |
| `commands.rs` | Agent lifecycle (spawn/kill child processes, capture logs), JSON persistence, and `scan_project_dir` project auto-detection |
| `pty.rs` | Interactive terminals via `portable-pty` — the **only** part that streams over Tauri events |
| `mcp.rs` | MCP server config CRUD + local npm scan + free-text config parsing |
| `mcp_agent.rs` | LLM tool-calling loops: `manager_chat` (control agents in natural language) and `run_mcp_agent`/`chat_with_mcp` (proxy to MCP servers over stdio JSON-RPC) |
| `llm.rs` | OpenAI-compatible LLM provider config + connection test |
| `ports.rs` | List listening ports / kill by port |
| `proxy.rs` | Caddy reverse-proxy config generation + Cloudflare Tunnel lifecycle (`TunnelStore`) |
| `github.rs` | Clone/inspect GitHub repos for the install flow |

### State & IPC model — this is the key thing to understand

- **Config is persisted; runtime state is not.** Agent *configs* live in `agents.json`; the live `AgentState` (status, pid, in-memory log buffer, spawned `Child` handles) lives only in `AgentStore` and is **lost on app restart**. A restart shows all agents as stopped even if their OS processes are still alive.
- **The frontend polls; the backend does not push** (except PTY). `App.tsx` polls `list_agents` every 3s and `get_agent_logs` for the selected agent every 2s. Logs are captured by per-process background threads reading stdout/stderr into the in-memory buffer.
- **Two IPC channels:** request/response `invoke()` for everything, and Tauri **events** used *only* by the terminal (`pty-data-{id}`, `pty-exit-{id}`).
- **Persistence locations** (`dirs_next`): `agents.json`, `llm_config.json`, `proxy.json`, `Caddyfile` under `data_dir()/agent-manager/`. MCP servers are read/written to the **shared Claude Desktop config** at `config_dir()/Claude/claude_desktop_config.json` — a deliberate cross-app integration, not a private file.

### Frontend

- **No router and one global store.** `App.tsx` switches between six views via a `page` string state; `store/agentStore.ts` (Zustand) is the only global store and is the single place that calls agent `invoke`s. Sidebar ordering is persisted to `localStorage`, not the backend.
- The **Manager** view is always mounted (CSS-hidden when inactive) so its chat session survives navigation — don't "fix" this by conditionally rendering it.
- `pages/` are full-screen views; `components/` are agent-panel pieces (list, detail, form, log viewer, terminal). Agent web UIs are embedded via `<iframe src="http://localhost:PORT">`; for token-gated UIs the `IframePanel` injects a script that auto-fills the WS URL + token and clicks connect.

### Cross-cutting notes

- **Project auto-detection** (`scan_project_dir` → `detect_python_entry`/`detect_node_entry`/...) infers command/args/port from files on disk (uv/FastAPI/Django/Streamlit/Flask, Node, Rust, Go). Edits to detection rules live entirely in `commands.rs`.
- **Process handling is Windows-first** (npm-global `.cmd`/`.bat` routed through `cmd.exe`, `#[cfg(windows)]` branches). When touching `start_agent` or `pty.rs`, check the macOS/Linux `#[cfg(not(windows))]` path too.
- **Manager/MCP agents** speak the OpenAI chat-completions `tools` API and loop up to `max_iterations` (default 10). MCP tool names are namespaced `{server}__{tool}`.

## Repo context

The Chinese `README.md` / English `README_EN.md` are the user-facing feature docs and the source of truth for product behavior.

### Fork branch policy (this is a fork of `Zafer-Liu/Agent_Manager`)

Remotes: `origin` = this fork (`changtimwu/Agent_Manager`); `upstream` = `Zafer-Liu/Agent_Manager` (fetch-only — its push URL is intentionally set to `DISABLE_NO_PUSH_TO_UPSTREAM`).

| Branch | Role |
|--------|------|
| `main` | **Clean mirror of `upstream/main` — never commit here directly.** |
| `personal` | Day-to-day working branch (= `main` + fork-local changes). **`CLAUDE.md` itself and other fork-only files live here, never on `main` or a feature branch.** |
| `feature/*` | One per contribution, cut from fresh `upstream/main`; PR targets **upstream**, not the fork. |

```bash
# Sync with upstream (periodically), then replay your work
git fetch upstream && git checkout main && git merge --ff-only upstream/main && git push origin main
git rebase main personal

# New experiment
git checkout personal && git checkout -b exp/whatever

# Contribute back (rare — see note)
git fetch upstream && git checkout -b fix/x upstream/main      # ...commit, push to origin...
gh pr create --repo Zafer-Liu/Agent_Manager --base main
```

Note: contributing upstream has been deprioritized — upstream commits multi-MB `.exe` installers directly into `Releases/` in git history (a release-packaging anti-pattern), suggesting the maintainer may not follow GitHub conventions. Weigh contribution effort accordingly.
