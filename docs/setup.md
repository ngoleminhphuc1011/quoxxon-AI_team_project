# Paperclip Setup Guide

How to get Paperclip running on your own machine so you have the same dashboard as the rest of the team.

**Time:** about 15 minutes, most of it waiting for a download.

Paperclip stores all its data locally, on your own computer. Nothing is shared through this repo, so you need your own instance. Your companies, agents and tasks will be separate from everyone else's — that is expected for now.

---

## 1. Prerequisites

| Requirement | Why | Check with |
|---|---|---|
| Node.js **24.15 or newer** | Paperclip runs on Node | `node --version` |
| Git | To clone this repo | `git --version` |

Install Node from [nodejs.org](https://nodejs.org/) (take the LTS build).

> **Note:** Paperclip's own README asks for Node 24.11+, but some of its dependencies want 24.15+. It still starts on 24.11 and only prints warnings, but install 24.15+ and avoid the noise.

You do **not** need pnpm, PostgreSQL, or Docker. Paperclip ships with its own embedded database, and we run it through `npx` rather than from source.

---

## 2. Start Paperclip

Run these two commands in a terminal. Any folder works — Paperclip does not install into the current directory.

```bash
# One time only: creates the config, database and keys
npx paperclipai onboard --yes

# Starts the server (leave this terminal open)
npx paperclipai run
```

The first run downloads the package and compiles one native module. **This takes several minutes and looks like it has frozen. It has not.** You may see `npm warn EBADENGINE` messages — those are harmless.

You are ready when a large `PAPERCLIP` banner appears:

```
Mode             embedded-postgres  |  static-ui
Bind             loopback (127.0.0.1)
Server           3100
UI               http://127.0.0.1:3100
```

Leave this terminal running. Closing it stops the server.

### Verify it works

In a second terminal:

```bash
curl http://127.0.0.1:3100/api/health
```

You want to see `"status":"ok"`.

> **Windows PowerShell:** `curl` is an alias for a different command there. Use `curl.exe` instead of `curl` for every command in this guide.

---

## 3. Get through the onboarding wizard

Open <http://127.0.0.1:3100> in your browser and create a company. Name it anything, for example `Quoxxon`.

The wizard will then ask you to create an agent and **connect a model**. This is where you will get stuck, so read this section before you start.

### What goes wrong

The wizard offers to sign in with a Claude subscription. Two problems:

1. Sign-in needs the `python3` command, which usually does not exist on Windows even when Python is installed. You will see: *"Browser sign-in requires Python 3 and a working local terminal."*
2. We have not yet decided whether to use a Claude subscription at all. That decision is still open.

There is no skip button, and the dashboard stays locked behind this screen.

### Why it happens

Every Paperclip agent moves through a lifecycle: `preparing` → `verifying` → `ready`. Only a `ready` agent can do work.

A `claude_local` agent *is* the Claude Code CLI running on your machine, so Paperclip will not mark it `ready` until that CLI can reach a model. Without one it sits in a `setup` hold forever, and the wizard keeps asking.

The wizard is really saying *"this company has no working agent yet."* As soon as **any** agent reaches `ready`, the dashboard unlocks.

### The way through

Create an agent that needs no model at all. The `process` adapter just runs a shell command, so Paperclip can verify it immediately.

This adapter cannot be chosen in the UI — it has to be created through the API. Two commands:

```bash
# 1. Find your company ID (it is different on every machine)
curl http://127.0.0.1:3100/api/companies

# 2. Create the agent — paste your company ID into the URL
curl -X POST http://127.0.0.1:3100/api/companies/YOUR_COMPANY_ID/agents \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Process Agent","role":"general","adapterType":"process","adapterConfig":{"command":"node","args":["--version"],"timeoutSec":30,"graceSec":15},"runtimeConfig":{"heartbeat":{"enabled":false,"wakeOnDemand":false}}}'
```

You should get back a block of JSON containing `"adapterType":"process"`.

Now reload <http://127.0.0.1:3100>. The dashboard should open.

> This agent is deliberately harmless: it runs `node --version` and its heartbeat is off, so it never starts on its own. Leave it that way until the team decides to test a real run.

---

## 4. Check your result

You are done when:

- [ ] `curl http://127.0.0.1:3100/api/health` returns `"status":"ok"`
- [ ] The dashboard opens without asking you to connect a model
- [ ] You can see both agents, one paused and one idle

`idle` means *ready and waiting for work*, not broken.

---

## 5. Safety rules

Paperclip keeps everything in `~/.paperclip/` (on Windows, `C:\Users\<you>\.paperclip\`).

- **Never copy that folder into this repo.** It contains a `secrets/` directory with your master key, and this repo is public.
- **Do not put real API keys or personal accounts into Paperclip yet.** We have not finished the security review.
- **Leave `dangerouslySkipPermissions` alone.** Paperclip's default agent config sets it to `true`, which would let an agent run any command without asking. It is harmless while agents are paused, and it is on the list to fix before any real run.

Your data is backed up automatically every hour to `~/.paperclip/instances/default/data/backups/`, kept for 30 days.

---

## 6. If something goes wrong

| Symptom | Cause | Fix |
|---|---|---|
| `npx` seems frozen for minutes | Compiling a native module on first run | Wait. Five minutes is normal |
| `npm warn EBADENGINE` | A dependency wants newer Node | Harmless. Upgrade to Node 24.15+ to silence it |
| `MaxListenersExceededWarning` | A warning from inside Paperclip | Harmless, ignore |
| "Browser sign-in requires Python 3" | Missing `python3` command | Do not fix this. Use the `process` agent in step 3 instead |
| Port 3100 already in use | Paperclip is already running | Check <http://127.0.0.1:3100> before starting another |
| `curl` behaves oddly on Windows | PowerShell aliases `curl` | Use `curl.exe` |

If you hit something not listed here, copy the **exact** error message into `notes/` rather than guessing at a fix. A well-recorded error is a useful result.

---

## 7. Where this fits

Paperclip is our **dashboard and agent manager**. It does not run AI models itself — it starts programs and reads their output.

```
Paperclip  →  starts a program  →  that program calls a model gateway  →  a model
```

Paperclip only handles the first arrow. Everything to the right is ours to design, which is why we are not locked into any one AI provider.

The model gateway (currently OmniRoute, still unverified) connects further down that chain, not inside Paperclip. See [`notes/paperclip.md`](../notes/paperclip.md) for the full audit.
