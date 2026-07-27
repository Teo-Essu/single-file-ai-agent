# Hosted Web Demo — Design

**Date:** 2026-07-27
**Status:** Approved, pending implementation plan

## Goal

Host `single-file-ai-agent` as a public web demo. A visitor opens a URL, chats
with the agent in the browser, and watches it read and edit files in a private
scratch workspace. No signup, no API key of their own.

## Constraints

- The tutorial is the product. `main.py`, `runbook/01–07`, and `tools/*.py` must
  not change. CLAUDE.md makes the runbook a mirror of `main.py` and `tools/` a
  duplicate of the tool bodies, so any edit to `main.py` fans out to both.
- We pay for inference, so spend must be bounded by construction.
- Platform-agnostic. The only requirement is one long-lived ASGI process with a
  writable temp directory.

## Threat model

The agent has no shell and no exec. Its entire capability surface is three
tools: read a path, list a path, write a path. The risk is therefore **path
escape**, not remote code execution.

Left unconfined, `_read_file` will open `/proc/self/environ` and disclose
`ANTHROPIC_API_KEY`; `_edit_file` will overwrite the server's own source. Both
are reachable through ordinary prompting — no exploit required.

Closing path escape is what makes a single shared container defensible. If the
agent ever grows a bash tool, this design is no longer sufficient and the
container-per-session alternative (below) becomes mandatory.

## Architecture

One ASGI process. A session is a confined temp directory plus an agent instance.

`AIAgent` is extended by subclassing, not modification. Every seam we need is
already a method:

- `_execute_tool` is the single dispatch point for all three tools — override it
  for the event feed and the tool-call cap.
- `_read_file` / `_list_files` / `_edit_file` — override for path confinement.
- `self.client` is assigned in `__init__` — replace it for metering.

`chat()` runs unmodified on a worker thread. This is why no hooks are needed on
`AIAgent` and why the tutorial stays untouched.

### Modules

All under `web/`.

| Module | Responsibility |
|---|---|
| `sandbox.py` | `confine(root, path)` resolves and rejects escapes. `SandboxedAgent(AIAgent)` overrides the three tool methods to route through it, and `_execute_tool` to emit events and enforce the per-turn tool-call cap. |
| `metering.py` | `MeteredClient` wraps `Anthropic`, records `usage` from each response, raises `BudgetExceeded` at the session ceiling, and retains the last exception it saw. `DailyLedger` holds the global spend cap. |
| `workspace.py` | Create a session workspace (`mkdtemp` + copy the seed tree); destroy it on reap. |
| `session.py` | `Session` (id, workspace, agent, counters, timestamps) and `SessionManager` (create, look up, idle sweep, concurrency limit). |
| `server.py` | ASGI app: `GET /` static page, `WS /ws` conversation, `GET /healthz`. |
| `sample_project/` | Seed tree. Small and deliberately flawed, so a visitor's first prompt produces a visible edit. |
| `static/index.html` | One page, vanilla JS: transcript, live tool-call feed, workspace file tree. |

`sandbox.py` carries the entire security boundary and is built and tested first.

## Data flow

1. Browser loads `/`, opens `WS /ws`.
2. Server checks `DailyLedger`. Over ceiling → send `closed`, disconnect.
3. Otherwise `SessionManager.create()`: seed workspace, build `MeteredClient`,
   build `SandboxedAgent` bound to that workspace. Send `ready` with the initial
   file tree.
4. Visitor sends `message`. Server runs `agent.chat(text)` via
   `asyncio.to_thread`, concurrently draining the event queue to the socket as
   `tool_use` and `tool_result` frames.
5. On return: send `assistant` text, then a freshly walked `files` tree so the UI
   can show what the turn changed.
6. One turn in flight per session. Messages arriving mid-turn get `busy`.
7. Teardown on disconnect, idle timeout, or any cap: `rmtree` the workspace, fold
   usage into the ledger.

## Limits

Env-tunable. Starting defaults:

| Setting | Default |
|---|---|
| User turns per session | 12 |
| Tool calls per turn | 15 |
| Tokens per session (in + out) | 150,000 |
| Idle timeout | 10 minutes |
| Concurrent sessions | 25 |
| Daily spend ceiling | operator-set USD |

The tool-call cap is the runaway-loop guard. The daily ceiling converts tokens to
cost through a per-model rate table and trips the `closed` path.

## Error handling

**Escape attempts.** `confine` rejection returns the model an error string
("path outside workspace") so it self-corrects; the call is logged server-side
and rendered in the tool feed as blocked. The resolved absolute path is never
echoed back to the client.

**Budget exhaustion and API errors.** `AIAgent.chat()` wraps its loop in
`except Exception as e: return f"Error: {str(e)}"` (main.py:235-236). Every
exception — `BudgetExceeded`, 429, overload, refusal — is therefore swallowed
into an ordinary string return. The web layer cannot distinguish a reply from a
failure by return value, and re-raising would require editing `main.py`.

Workaround: `MeteredClient` retains the last exception it saw and the current
budget state. After `chat()` returns, the server inspects that state and emits a
typed `error` or `limit` frame instead of the string. This indirection is
deliberate and must be preserved.

**Mid-turn disconnect.** The worker thread cannot be cancelled cleanly. Let
`chat()` finish, discard the output, reap. The per-turn tool-call cap bounds the
runtime.

**Defense in depth.** Pop `ANTHROPIC_API_KEY` from `os.environ` once the client
is constructed. Confinement already blocks `/proc/self/environ`; this costs one
line.

## Testing

pytest scoped to `web/`, so the tutorial itself remains free of build steps. No
live API calls in the suite — everything runs against a fake client. A single
real-API smoke test is marked and skipped by default, run by hand before deploy.

Priority follows risk:

1. **`confine()`**, table-driven: relative, nested, `..` traversal, absolute
   inside, absolute outside, symlink inside pointing out, empty, `.`, null byte.
2. **Resolved-path usage**: assert the tool methods open the `Path` that
   `confine` returned, not the original model-supplied string. If they re-open
   the raw string the boundary is decorative and every other test still passes.
3. **Runaway guard**: fake client returning a `tool_use` block forever; assert
   termination at the tool-call cap.
4. **Swallowing workaround**: fake client raising `BudgetExceeded`; assert the
   post-`chat()` inspection catches it. Without this test a regression silently
   surfaces failures as normal assistant replies.
5. **Tool overrides** against a real tmpdir: escaping reads return an error
   string rather than raising or reading; escaping writes create nothing.
6. **Session lifecycle**: seeded on create, `rmtree`'d on reap, concurrency limit
   rejects.
7. **Websocket happy path**: connect → `ready` + tree → message → tool frames →
   `assistant` + updated tree.

## Alternatives considered

**Container per session.** Each visitor gets a short-lived container, making
isolation the kernel's job rather than `confine`'s. Rejected for now: it adds an
orchestration layer, multi-second cold starts, per-visitor cost, and worse local
development, to guard three file operations. This is the upgrade path if the
agent gains exec.

**Serverless request/response.** One POST per turn. Rejected: the agent loop is
stateful and the workspace would need rehydrating from object storage on every
call, fighting the architecture and losing streaming.

**Virtual in-memory filesystem.** Strongest isolation and cheapest to run, but
the tool implementations would diverge from the tutorial's real ones, weakening
the artifact the demo exists to advertise.

**Editing `main.py` for hooks.** The original plan was small additive hooks
(`workspace_root`, `max_turns`, an event callback). Subclassing supplies all
three seams without touching the file, avoiding fan-out to `runbook/` and
`tools/`.
