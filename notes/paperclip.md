# Paperclip — Evaluation Notes (Audit)

- **Repo:** [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- **Purpose:** Evaluate Paperclip as the orchestration backbone for Quoxxon
- **Phase:** Weeks 1–2, audit and keep/drop decision

## Check status

| Item | Result |
|---|---|
| Node.js (requires ≥ 24.11) | ✅ v24.11.1 |
| pnpm (requires ≥ 9.15) | ❌ Not installed. Only needed when running from source |
| Paperclip instance | ✅ `~/.paperclip/instances/default` already onboarded (first run 2026-11-26) |
| Paperclip source code | Not cloned (not needed for `npx`). If cloned, keep it outside this repo (e.g. `d:\PROJECTS\paperclip`) |
| Test run, UI at :3100 | ✅ Running, `/api/health` returns `ok` (2026-11-27) |

---

## 1. License

- **Type:** MIT License.
- **Commercial use:** Allowed, with no copyleft terms. Code we build on top does not have to be open-sourced.
- **Only obligation:** Keep the copyright notice and the MIT license text in any distribution.

## 2. Requirements and how to run

**System requirements**

| Run mode | Needs |
|---|---|
| Quickstart via `npx` | Node.js ≥ 24.11 |
| From source (dev) | Node.js ≥ 24.11, pnpm ≥ 9.15 |

**Commands**

```bash
# Quickstart (no clone needed)
npx paperclipai onboard --yes   # creates config, database, master key
npx paperclipai run             # starts the server

# From source
git clone https://github.com/paperclipai/paperclip.git
cd paperclip
pnpm install
pnpm dev
```

**Default ports**

| Service | Port |
|---|---|
| API and Web UI | `3100` (`http://localhost:3100`) |
| External PostgreSQL (Docker Compose, optional) | `5432` |

## 3. Data storage

- **Core database:** PostgreSQL, required. Stores issues, agents, runs, costs and auth.
- **Default mode (embedded):** When `DATABASE_URL` is not set, Paperclip runs an embedded PostgreSQL and stores data in `~/.paperclip/instances/default/db/`.
- **External mode:** Connects to a separate PostgreSQL (Docker or cloud) through the `DATABASE_URL` environment variable.
- **SQLite:** Not supported as the main database, because the migrations are written for PostgreSQL.

> ⚠️ `~/.paperclip/instances/default/` contains a `secrets/` folder (master key). Never copy this folder into the repo.

## 4. Adapter architecture (agent integration)

Paperclip **does not run models itself**. It orchestrates external agents through **adapters**. When triggered, an adapter calls the agent runtime, captures `stdout`, counts tokens and cost, and normalizes the transcript for the UI.

| Adapter | Description |
|---|---|
| `claude_local` | Claude Code CLI running locally, supports ACP (Agent Client Protocol) |
| `codex_local` | OpenAI Codex CLI running locally, with its own credential home, supports ACP |
| `opencode_local` | OpenCode CLI running locally, works with many model providers |
| `cursor` | Cursor in background mode |
| `gemini_local` | Gemini CLI |
| `hermes_local` | Hermes Agent |
| `openclaw_gateway` | OpenClaw gateway |
| `process` | Runs any shell command, used to plug in custom frameworks (LangGraph, CrewAI…) |
| `http` | Sends webhooks to an external agent server |

**What this means for Quoxxon:** `process` and `http` are the two main extension points. They let us plug in our own agents without changing Paperclip's source code.

## 5. Heartbeat and state management

**Heartbeat (execution cycle)**

Agents do not run continuously. Each unit of work is a **short execution window (heartbeat)**, triggered by:

- a schedule (timer)
- a new task or issue being assigned
- a new comment
- a blocker being cleared
- a manual trigger

**One heartbeat, step by step**

1. Paperclip reads the agent's `adapterType` and `adapterConfig`.
2. It calls `execute()` with a payload: wake reason, task ID, metadata.
3. The agent does the work and leaves a durable trace (audit log).
4. Paperclip records the outcome (**run liveness**):

| Status | Meaning |
|---|---|
| `completed` | Done |
| `advanced` | Made progress, needs another run |
| `plan_only` | Planned only, nothing executed |
| `empty_response` | No response |
| `blocked` | Blocked, needs intervention |
| `failed` | Failed |

Based on this status, Paperclip decides whether to wake the agent again (continuation wake) or escalate.

**Session state (session reuse)**

- **Codec-based state adapter:** Serializes and stores session state tied to each agent's identity.
- **Context restore:** Each heartbeat resumes the previous session, so the agent keeps the files it read, earlier decisions and its tool-call history.
- **Isolation:** Each run can use its own workspace (Git worktree) and its own credential scope, so agents do not conflict.

---

## Test run results

**2026-11-27: server started successfully**

- **Command:** `npx --yes paperclipai run`. The first run downloads the package and compiles one native module with `node-gyp`, which takes a few minutes.
- **Version:** `paperclipai` 2026.1117.0
- **Mode:** `embedded-postgres`, `local_trusted`, bound to loopback `127.0.0.1` only (not reachable from the network)
- **URLs:** UI at http://127.0.0.1:3100, health at http://127.0.0.1:3100/api/health
- **Embedded PostgreSQL port:** `54329` (not the usual 5432)
- **Defaults observed:** heartbeat every 30 s; DB backup every 60 min, kept 30 days, in `~/.paperclip/instances/default/data/backups/`
- **Plugins:** none loaded (0 tools)

**Warnings (not errors)**

```
npm warn EBADENGINE Unsupported engine {
npm warn EBADENGINE   package: 'jsdom@30.1.3',
npm warn EBADENGINE   required: { node: '^22.22.2 || ^24.15.0 || >=26.0.0' },
npm warn EBADENGINE   current: { node: 'v24.11.1', npm: '11.6.2' }
```

Some dependencies want Node ≥ 24.15. The server runs anyway, but upgrading Node to the latest 24.x LTS is recommended before deeper testing.

```
MaxListenersExceededWarning: Possible EventEmitter memory leak detected. 11 close listeners added to [Server].
```

This is a Node runtime warning from Paperclip itself. No action needed for now.

**Not tested yet:** creating a company and an agent in the UI.

## Open questions

- [ ] Which earlier run created the data in `~/.paperclip`? Reuse it or create a new instance?
- [ ] Does the `claude_local` adapter work with our current Claude plan? Do the terms of service allow it?
- [ ] Where are budgets and approvals configured: per agent or per company?
