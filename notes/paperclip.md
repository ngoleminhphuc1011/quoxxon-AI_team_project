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
| Company and agents created | ✅ Company "Quoxxon", 2 agents (2026-11-28) |
| Dashboard reachable | ✅ After creating a `process` agent, see "Onboarding gate" below |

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

**2026-11-28: onboarding gate and the agent lifecycle**

Created company "Quoxxon" and agent "Quox bot" through the UI. The wizard then demanded a model connection and locked the dashboard behind a "Connect a model" screen with no skip button.

**Symptom**

```
Browser sign-in requires Python 3 and a working local terminal.
Install Python 3 on this execution host, then start sign-in again.
```

The machine has Python 3.15, but the command is `python`, not `python3`. Not confirmed whether that naming is the actual cause.

**Cause**

Agents move through a lifecycle: `preparing` → `verifying` → `ready`. Only `ready` agents can work. Observed state of the two agents:

| Agent | Adapter | Lifecycle | Holds |
|---|---|---|---|
| Quox bot | `claude_local` | `paused` | `['setup']` |
| Test Process Agent | `process` | `ready` | none |

A `claude_local` agent *is* the Claude Code CLI on this machine, so Paperclip will not verify it until that CLI can reach a model. Without one it stays in a `setup` hold.

**Workaround**

Create an agent that needs no model. `process` only runs a shell command, so it verifies immediately:

```bash
curl -X POST http://127.0.0.1:3100/api/companies/<COMPANY_ID>/agents \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Process Agent","role":"general","adapterType":"process",
       "adapterConfig":{"command":"node","args":["--version"],"timeoutSec":30,"graceSec":15},
       "runtimeConfig":{"heartbeat":{"enabled":false,"wakeOnDemand":false}}}'
```

Returned HTTP 201 and reached `ready` within seconds. The dashboard unlocked on reload.

> **Inference, not documented:** the gate appears to check whether the company has any `ready` agent, rather than targeting a specific agent. This matches the observed behaviour but was not confirmed against Paperclip's source.

Note: `process` cannot be selected in the UI at all. It is API-only (docs.paperclip.ing/reference/adapters/process).

**⚠️ Risky defaults found on "Quox bot"**

| Setting | Default | Risk |
|---|---|---|
| `dangerouslySkipPermissions` | `true` | The agent runtime would run any command without asking |
| `maxTurnsPerRun` | `1000` | Up to 1000 steps in a single run |

These conflict with our hard-limits principle. Harmless while agents are paused, but must be changed before any real run. Note that the `opencode_local` custom-provider override is documented as only applying when `dangerouslySkipPermissions` is on — that tension needs resolving in the security phase.

**Not tested yet:** running an agent, budgets, approval gates.

## Connecting a model gateway (OmniRoute)

Paperclip does not call models. It starts programs and reads their output:

```
Paperclip → starts a program → that program calls a gateway → a model provider
```

Paperclip only owns the first arrow, so no provider lock-in is enforced by it.

The `opencode_local` adapter documents a **custom OpenAI-compatible endpoint**, which is the likely integration point for OmniRoute (docs.paperclip.ing/reference/adapters/opencode):

- `PAPERCLIP_OPENCODE_PROVIDERS` takes a JSON provider definition with a `baseURL` and `apiKey`
- the agent's `model` is then set to `provider/model`
- ⚠️ documented as applying only when `dangerouslySkipPermissions` is on

**Unverified:** whether OmniRoute exposes an OpenAI-compatible API, its license, and the terms of the providers it routes to.

## Decisions

| Date | Decision | Reason |
|---|---|---|
| 2026-11-28 | Keep Paperclip as dashboard and agent manager | Runs locally, MIT, adapter model avoids lock-in |
| 2026-11-28 | Do not connect a Claude subscription yet | Terms-of-service question unresolved |
| 2026-11-28 | Each team member runs their own instance | Data is local to each machine; sharing needs auth config |

## Open questions

- [ ] Does OmniRoute expose an OpenAI-compatible API? What license and provider terms?
- [ ] Does the `claude_local` adapter comply with Anthropic's terms for automated use?
- [ ] Can `dangerouslySkipPermissions` be turned off without losing the custom-provider override?
- [ ] Can an existing agent's `adapterType` be changed, or must a new agent be created? (undocumented)
- [ ] Where are budgets and approval gates configured: per agent or per company?
- [ ] How do we share one instance across two people later? (Tailscale + auth mode, untested)

## Next session

1. Verify OmniRoute: license, API shape, provider terms
2. Upgrade Node to 24.15+ and re-run
3. Test one real agent run with the `process` adapter (no AI, just a shell command)
