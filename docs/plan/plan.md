# Telegram-Claude Bridge: Implementation Plan

## Overview

A two-component system where the bridge acts as a **dispatcher** — routing Telegram conversations to headless Claude Code CLI instances and coordinating their results back to the thread. The bridge is not a pipe; it is an orchestrator of Claude processes.

Each Telegram forum topic maps to an **orchestrator** Claude session: a persistent, resumed `claude` interactive process that understands the user's intent, delegates parallelisable sub-tasks to **worker** instances, and synthesises responses. Workers are short-lived, fresh-session Claude processes spawned by the orchestrator and managed by the bridge. The bridge routes worker results back to both the Telegram thread and the orchestrator's context.

A lightweight proxy on ardenone-cluster isolates the Telegram bot token. The bridge on Hetzner EX44 handles all dispatch logic, session management, worker lifecycle, media processing, and state persistence.

```
Telegram API  <--token-->  Proxy (ardenone-cluster)  <--Tailscale-->  Bridge (EX44) [dispatcher]
                                                                              │
                                                             ┌────────────────┴────────────────┐
                                                             │                                 │
                                                      Orchestrator Claude              Worker Claude(s)
                                                      (resumed session)                (fresh sessions)
                                                      understands + delegates          execute sub-tasks
                                                      synthesises + responds           report results back
```

---

## Component 1: Proxy (ardenone-cluster)

### Purpose

Hold the Telegram bot token and act as a dumb authenticated pipe. No routing, no state, no interpretation of message content.

### Technology

- **Language:** Go (same as bridge — shared module, single build system)
- **Runtime:** Single-container Deployment in its own namespace on ardenone-cluster
- **Networking:** Tailscale sidecar or host networking for Tailscale access; no public ingress

### Telegram Communication

The proxy long-polls Telegram using `getUpdates` with:
- `timeout=30` (long-poll interval)
- `offset` tracking (last `update_id + 1`) for the Telegram API
- `allowed_updates` filter to reduce noise (only `message`, `edited_message`, `callback_query`, `my_chat_member`, and forum topic service messages)

The bridge-facing `/updates` endpoint uses a separate explicit cumulative acknowledgement. The proxy retains normalized updates after advancing Telegram's offset and returns the retained buffer until the bridge sends `ack=<update_id>` on a later poll. A poll without `ack` acknowledges nothing; this is at-least-once delivery, not implicit acknowledgement on the next poll. The retained buffer and offset are persisted together in `OFFSET_FILE_PATH`, with a bounded drop-oldest policy if the bridge is unavailable long enough to exceed the buffer cap. See the [data contract](data-contract.md#acknowledgement-and-delivery-semantics) for crash, replay, and mixed-version behavior.

Long-polling chosen over webhooks because:
- No public IP or HTTPS endpoint needed
- Auto-recovers from transient network failures
- Simpler deployment (no TLS cert management)

### Proxy HTTP API

Exposed only over Tailscale. No authentication on the proxy API itself — Tailscale ACLs restrict access to the EX44 node.

#### Inbound (Telegram → Bridge)

```
GET /updates?timeout=30[&ack=<highest-durably-recorded-update-id>]
```

Returns the retained Telegram updates, stripped of any auth context. The optional `ack` is cumulative and discards retained updates through the supplied `update_id` before returning the response. On the first call, omit it; on later calls, send the highest update ID durably recorded by the bridge. The proxy translates each Telegram Update object into a normalized envelope:

```json
{
  "update_id": 123456789,
  "type": "message",
  "chat_id": -1001234567890,
  "thread_id": 42,
  "from_user": {
    "id": 789,
    "first_name": "Jed",
    "username": "jedarden"
  },
  "message_id": 1001,
  "timestamp": 1712169600,
  "content": {
    "type": "text",
    "text": "refactor the error handling",
    "entities": [...]
  },
  "reply_to_message_id": 999
}
```

This is the v1 envelope defined in [data-contract.md](data-contract.md#update-envelope). `from_user` is the sender object; there is no `from_user_id` field. `content` is a discriminated object, and media metadata such as `file_id`, dimensions, captions, and MIME type is nested in that object; there is no top-level `media` array. Optional fields are omitted rather than emitted as `null`.

The proxy normalizes both an absent Telegram `message_thread_id` and Telegram's General-topic ID (`1`) to an omitted `thread_id`. Named topic IDs are preserved. The bridge still treats an incoming `thread_id: 1` as General for compatibility with an older proxy, but v1 producers must omit it. The earlier `from_user_id`/top-level `media` example was a pre-implementation draft and is not a supported v1 wire shape; a mixed deployment must use an adapter or upgrade both sides together.

For media messages, the proxy keeps the Telegram file reference behind its token boundary. The normalized `content` object carries the proxy-scoped `file_id`; the bridge downloads bytes through the proxy's file endpoint:

```
GET /file/<file_id>
```

Returns the raw file bytes. The bridge never constructs a Telegram file URL (which would require the token).

#### Outbound (Bridge → Telegram)

```
POST /send
{
  "chat_id": -1001234567890,
  "thread_id": 42,
  "text": "Here's the refactored code...",
  "parse_mode": "HTML",
  "reply_to_message_id": 1001
}

POST /send_photo
POST /send_document
POST /send_video
POST /send_audio
```

Each accepts a JSON body with chat routing fields. Media endpoints accept multipart form data. The proxy injects the bot token and forwards to the Telegram Bot API. Returns the Telegram API response (including `message_id` for subsequent edits).

```
POST /edit
{
  "chat_id": -1001234567890,
  "message_id": 2001,
  "text": "Updated streaming response...",
  "parse_mode": "HTML"
}
```

For progressive streaming updates via `editMessageText`.

#### Topic Management (Bridge → Telegram)

```
POST /create_topic
{ "chat_id": ..., "name": "...", "icon_color": 7322096 }

POST /close_topic
{ "chat_id": ..., "thread_id": ... }

POST /reopen_topic
{ "chat_id": ..., "thread_id": ... }

POST /edit_topic
{ "chat_id": ..., "thread_id": ..., "name": "...", "icon_color": ... }
```

Thin wrappers around `createForumTopic`, `closeForumTopic`, `reopenForumTopic`, `editForumTopic`.

#### Callback Queries

```
POST /answer_callback
{ "callback_query_id": "...", "text": "Approved" }
```

For responding to inline keyboard button presses.

### Token Storage

Token fetched from ExternalSecret-managed Kubernetes Secret at pod startup, held only in memory. Never written to disk, never in the pod spec or environment variable literals in manifests.

ExternalSecret in `declarative-config/k8s/ardenone-cluster/telegram-bridge/external-secret.yml` references the bot token secret. The Secret object is managed by the cluster's external secret operator and synced to the pod at runtime.

### Deployment

- Namespace: `telegram-bridge` on ardenone-cluster
- Manifests in `declarative-config` repo under `k8s/ardenone-cluster/telegram-bridge/`
- ArgoCD Application for GitOps sync
- Resource limits: 64Mi memory, 100m CPU (this is a tiny workload)
- Health check: `GET /health` returns 200 if Telegram polling is active
- Single replica (no HA needed — bridge handles reconnection)

---

## Component 2: Bridge (Hetzner EX44)

### Purpose

The bridge is the dispatcher and message bus. It routes Telegram messages to the correct orchestrator session, intercepts synthetic tool calls from the orchestrator stream (`spawn_worker`, `update_progress`) to manage worker lifecycles, routes worker results back to the thread and to the orchestrator's context, and handles all state, media, and formatting. No Claude logic runs in the bridge itself — it only manages processes and routes data.

### Technology

- **Language:** Go
- **HTTP:** stdlib `net/http` for client to proxy
- **Claude integration:** Interactive Claude CLI via PTY, one tmux pane per active topic. Each session runs `claude --resume <session_id>` in a persistent tmux pane within the `telegram-bridge` session. Prompts are injected via tmux bracketed paste mode (`tmux paste-buffer -p`); responses are extracted **primarily via a stop-hook mechanism** (Claude's `--stop-hook` writes final response to `$BRIDGE_RESPONSE_FILE` which the bridge polls atomically via a `.ready` sentinel file) with **tmux capture-pane screen scraping** as fallback. Billing uses subscription (not API credits) because `claude` runs in a real TTY context, not headless `-p` mode.
- **Media processing:** `whisper` CLI for audio transcription, `ffmpeg` CLI for video frame/audio extraction (both invoked as subprocesses)
- **State:** SQLite via `modernc.org/sqlite` (pure Go, no CGo)
- **Runtime:** single static binary, systemd unit on EX44

### Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                          Bridge (EX44) — Dispatcher                  │
│                                                                      │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────────────────────────┐ │
│  │  Poller   │→│   Router     │→│         Session Manager          │ │
│  │ /updates  │  │ chat/thread  │  │                                 │ │
│  └──────────┘  └──────────────┘  │  TopicWorker (per topic)        │ │
│                                  │  ├─ PTY goroutine                │ │
│                                  │  │    tmux pane (1 per topic)    │ │
│                                  │  │    claude --resume session_id │ │
│                                  │  │    --append-system-prompt     │ │
│                                  │  │    PTY write (bracketed paste)│ │
│                                  │  │    stop-hook file extraction  │ │
│                                  │  │    tmux capture-pane fallback │ │
│                                  │  │                               │ │
│                                  │  │  Intercepts synthetic tools:  │ │
│                                  │  │  ├─ spawn_worker → WorkerPool │ │
│                                  │  │  └─ update_progress → Sender  │ │
│                                  │  │                               │ │
│                                  │  └─ WorkerPool                   │ │
│                                  │       Worker pane (per worker)   │ │
│                                  │       claude (fresh session)     │ │
│                                  │       result → thread + context  │ │
│                                  └─────────────────────────────────┘ │
│                                                                      │
│  ┌──────────────┐  ┌──────────────────────────────────────────────┐  │
│  │  Command     │  │  State (SQLite)                              │  │
│  │  Handler     │  │  groups · sessions · workers · cost_events   │  │
│  │  /new /close │  │  subtasks · background_jobs · snippets       │  │
│  │  /model etc  │  │  conversation_messages · sent_messages       │  │
│  └──────────────┘  └──────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │  Media       │  │  Sender       │  │  Intent       │               │
│  │  Processor   │  │  POST /send   │  │  Detector     │               │
│  │  Whisper     │  │  POST /edit   │  │  (NL parsing) │               │
│  │  ffmpeg      │  │  POST /send_* │  │               │               │
│  └──────────────┘  └──────────────┘  └──────────────┘               │
└──────────────────────────────────────────────────────────────────────┘
```

### Module Breakdown

#### 1. Poller

Polls the proxy's `/updates` endpoint in a loop. Maintains its own long-poll timeout matching the proxy's Telegram poll. On connection failure, retries with exponential backoff (1s, 2s, 4s, 8s, max 30s). Deserializes update envelopes and dispatches to the Router.

```go
func pollLoop(ctx context.Context, proxyURL string, router *Router) {
    backoff := time.Second
    for {
        updates, err := fetchUpdates(ctx, proxyURL, 35*time.Second)
        if err != nil {
            time.Sleep(backoff)
            backoff = min(backoff*2, 30*time.Second)
            continue
        }
        backoff = time.Second
        for _, update := range updates {
            router.Route(ctx, update)
        }
    }
}
```

#### 2. Router

Looks up `(chat_id, thread_id)` in the SQLite routing table:

- **General topic (canonical `thread_id` omitted; legacy `thread_id == 1` also accepted):** dispatch to Command Handler
- **Known topic:** dispatch to Session Manager with existing session
- **Unknown topic:** create new session via Session Manager, register in routing table
- **Callback queries:** dispatch to the session that sent the inline keyboard
- **Service messages** (`forum_topic_closed`, `forum_topic_reopened`, `forum_topic_created`): dispatch to Topic Lifecycle handler

#### 3. Session Manager

The Session Manager implements the dispatcher pattern. It manages two categories of Claude CLI process per topic:

**Orchestrator** — the on-demand, resumed session for a topic. Spawns a tmux pane within the `telegram-bridge` session only when a message arrives. After the response is complete, a short idle timer (`pane_idle_ttl`, default 5 min) keeps the pane warm for follow-up messages. When the timer expires the pane is killed; the `session_id` persists in SQLite so the next message resumes the conversation via `--resume`. Understands user intent, decides what to delegate, posts progress updates, and synthesises the final response.

**Worker** — a short-lived, fresh-session process dispatched by the orchestrator via the `spawn_worker` synthetic tool. Also runs in its own tmux pane, torn down immediately on completion. Executes one concrete sub-task (research, code generation, analysis, etc.). Multiple workers can run in parallel across panes. Results are posted to the thread immediately and injected back into the orchestrator's context on the next turn.

**Pane lifecycle (dynamic load/unload):**

```
Message arrives for topic
        │
        ▼
Pane alive for topic?
   ├── Yes (warm)  → inject prompt via PTY write immediately
   └── No  (cold) → spawn pane:
                     tmux new-window -t telegram-bridge -n "topic-<thread_id>"
                       "claude --resume <session_id>
                               <permission_flags>   # from group permission_mode
                               --model <topic_model>
                               --cwd <project_dir>
                               --append-system-prompt '<dispatcher context>'
                               --stop-hook scripts/bridge-stop-hook.sh"
                     wait for startup handshake (~3s: DA query + trust dismiss + ready)
                     inject prompt via bracketed paste

Response extracted
        │
        ▼
Reset idle timer (pane_idle_ttl = 5 min)
        │
        ▼  (timer fires with no new message)
tmux kill-pane  →  pane_state = idle  (session_id kept in SQLite)
```

Cold-start latency is ~3–4s (claude startup + PTY handshake). Warm injection is near-instant. The `pane_idle_ttl` is configurable per group — set higher for active development sessions, lower for rarely-used topics.

**Worker invocation (transient tmux pane, spawned on spawn_worker tool call):**

```
# Fresh pane per worker, torn down on completion
tmux new-window -t telegram-bridge -n "worker-<worker_id>" \
  "claude <permission_flags> \
          --model <worker_model_or_default> \
          --cwd <project_dir> \
          --disallowed-tools spawn_worker"

# Prompt injected via bracketed paste; result extracted via stop-hook file or tmux capture-pane
# Pane closed after result captured
```

Workers do not get `--resume` (fresh session each time) and cannot call `spawn_worker` (depth limit = 1).

**Key CLI flags and PTY mechanics:**
- Interactive mode (no `-p`) — claude runs in REPL mode, billing via subscription
- `--resume <session_id>` — orchestrator only; restores full conversation context across pane restarts
- `--append-system-prompt` — injects dispatcher context into orchestrator (see Phase 8)
- `--disallowed-tools spawn_worker` — workers cannot recursively spawn
- `--model` — per-session or per-worker model override
- `--allowed-tools` / `--disallowed-tools` — tool restrictions per group
- `--stop-hook scripts/bridge-stop-hook.sh` — writes final response to `$BRIDGE_RESPONSE_FILE` for authoritative extraction
- **Response extraction (primary):** Stop-hook file polling — the stop-hook reads Claude's transcript JSONL, extracts the last assistant message, writes atomically to `.tmp` → rename → touches `.ready`. The bridge polls `.ready` and reads the file.
- **Response extraction (fallback):** tmux capture-pane — if stop-hook fails or no file produced, bridge scrapes screen via `tmux capture-pane -p -t <paneTarget>`.
- Bracketed paste mode (`\x1b[200~` … `\x1b[201~`) — injects multi-line prompts without triggering premature submission
- `PRE_RESP_TIMEOUT = 120s` — wait for first `●` after prompt injection
- `IDLE_TIMEOUT = 45s` — session considered done after 45s silence past last response chunk

**Synthetic tools intercepted by the bridge** (not real Anthropic tools — described via system prompt):

| Tool | Bridge action |
|---|---|
| `spawn_worker(prompt, model?)` | Insert workers row, spawn goroutine, return `{worker_id, status: "dispatched"}` immediately |
| `update_progress(message)` | POST message to thread, return `{ok: true}` immediately |

The scanner loop in `invokeClaudeAPI` intercepts `tool_use` blocks with these names before they reach the `result` event, handles them synchronously (DB write + goroutine spawn), and writes the `tool_result` back to the subprocess stdin so the orchestrator continues without stalling.

**PTY output parsing:**
- Response start detected by `●` (U+25CF) sentinel in PTY byte stream
- Tool use detected by watching for known tool-start patterns in the VT100 screen buffer (tmux capture-pane fallback)
- Response end detected by `────` separator bars and subsequent idle gap
- **Primary extraction:** Stop-hook file (`$BRIDGE_RESPONSE_FILE.ready` signals completion, file contains last assistant message)
- **Fallback extraction:** tmux capture-pane screen scraping if stop-hook fails
- Session ID captured from the initial pane startup output (claude prints it on attach/resume)
- Cost/usage tracked via `cost_events` table with per-message token counts (from Claude stop-hook transcript)

**Worker goroutine on completion:**
1. Update `workers` row: `status=done`, `result=...`, `finished_at=now`
2. Post to thread: `⚙️ Worker [N] done: <truncated result>`
3. Append to `SessionManager.pendingWorkerResults[(chatID,threadID)]`

**Next orchestrator prompt construction:**
```
[Worker results available]
Worker 1 (<model>): <result>
Worker 2 (<model>): error — <error>

[User message]
<user text>
```

The `pendingWorkerResults` map is drained atomically at the start of each `processBatch`.

**Orchestrator session lifecycle:**
- **Create:** First message to a new topic — launch pane (no `--resume`), capture `session_id` from startup output, store in SQLite, start idle timer
- **Warm resume:** Message arrives while pane is alive — inject prompt directly, reset idle timer
- **Cold resume:** Message arrives after pane was culled — relaunch with `--resume <session_id>`, wait for startup handshake, inject prompt, start idle timer
- **Idle cull:** `pane_idle_ttl` expires — `tmux kill-pane`, set `pane_state=idle`; `session_id` retained in SQLite
- **Close:** `/close`, topic deletion, or natural language close intent — `tmux kill-pane`, mark `status=closed` in SQLite; session permanently ended

**Concurrency model:**
- One orchestrator goroutine per topic (non-blocking worker, messages buffer in `pending` slice)
- N worker goroutines per topic (parallel, bounded by `groups.max_workers`)
- Workers post to thread and inject context independently of the orchestrator

**Timeout:**
- Orchestrator: `groups.timeout_sec` (default 1800s), `0` = no deadline
- Workers: inherit group default; can be overridden per `spawn_worker` call
- Bridge-side progress ticker fires every `groups.progress_interval_sec` (default 120s) if no output sent

```go
// PTY read loop with timeout
select {
case resp := <-ptyResponseCh:
    // response extracted from stop-hook file or tmux capture-pane
case <-time.After(timeout):
    // kill the pane, notify user in Telegram
    tmuxKillPane(paneID)
}
```

**File/image attachments:** Files downloaded from the proxy are saved to a temp directory and referenced in the prompt text. Claude Code's `Read` tool can process images, PDFs, code files, and notebooks from the filesystem. The prompt includes the file path:

```
[User sent an image: /tmp/telegram-bridge/12345/photo.jpg]
Please analyze this screenshot.
```

Claude Code will use its `Read` tool to open the file.

#### 4. Media Processor

Handles non-text message types before they reach Claude.

**Images:**
- Download from proxy via `GET /file/<file_id>`
- Resize to ~800px on the long edge (save tokens, ~1334 tokens per 1000x1000)
- Save to `/tmp/telegram-bridge/<chat_id>/<message_id>.jpg`
- Reference in prompt text so Claude Code's `Read` tool can open it

**Voice/Audio:**
- Download from proxy
- Transcribe via Whisper (`whisper --model turbo --output-format txt`)
- Prepend transcription to the text prompt: `[Voice message transcription]: <text>`
- Retain original audio path for reference

**Video:**
- Download from proxy
- Extract keyframes: `ffmpeg -i video.mp4 -vf "fps=0.5,scale=800:-1" frame_%04d.jpg`
- Extract audio track: `ffmpeg -i video.mp4 -vn -acodec pcm_s16le audio.wav`
- Transcribe audio via Whisper
- Combine: attach keyframes as images + prepend audio transcription as text

**Documents:**
- Download from proxy
- If Claude-compatible (text, code, PDF, images, notebooks): save to temp dir, reference path in prompt
- If incompatible (Office docs, archives): attempt conversion or notify user of limitation

**Cleanup:** Temp files cleaned up after session processes the message. Configurable retention for debugging.

#### 5. Command Handler

Processes bot commands. Commands are recognized in both the General topic and non-General topics, but the available commands differ by context.

**General topic commands (group-level):**

| Command | Action |
|---|---|
| `/status` | List active sessions in this group with last activity time |
| `/sessions` | List all sessions across all groups (admin only) |
| `/cwd [path]` | View or set the default working directory for this group |
| `/new [name]` | Create a new topic and Claude session (admin only) |
| `/close [topic]` | Close a topic and optionally end its Claude session (admin only) |
| `/model [name]` | View the default model; changing it requires admin access |
| `/timeout [seconds]` | View the prompt timeout; changing it requires admin access |
| `/budget [usd]` | View the max budget; changing it requires admin access |
| `/cost` | Show cost breakdown (group total / daily trend / per-topic / per-user) |
| `/help` | Show available commands |
| `/ping` | Health check — responds with latency to proxy and Claude |
| `/version` | Show bridge and proxy versions (semver + commit hash) |
| `/update` | (admin) Trigger self-update check and apply if available |

**Topic commands (session-level):**

| Command | Action |
|---|---|
| `/model [name]` | View the model; changing it requires admin access. Overrides group default. |
| `/haiku` | Set this topic to `claude-haiku-4-5` (admin only) |
| `/sonnet` | Set this topic to `claude-sonnet-4-6` (admin only) |
| `/opus` | Set this topic to `claude-opus-4-6` (admin only) |
| `/color [name]` | Set topic icon color (`active`, `complete`, `blocked`, `error`, `review`, `research`) |
| `/notify [mode]` | Set notification mode (`live`, `summary`, `quiet`) |
| `/context <thread_id>` | Inject context from another topic into this session |
| `/snippet <name> <content>` | Save a named context snippet |
| `/snippets` | List saved snippets |
| `/info` | Show session info: model, cwd, session_id, cost, message count, notify mode, timeout |
| `/dispatch [on|off|default]` | Read dispatcher mode; changing it requires admin access |
| `/timeout [N]` | Read the timeout; changing it requires admin access |
| `/cancel` | Cancel the running request (admin only) |
| `/parallel <prompts>` | Run up to 5 prompts in parallel (separate with `---`) |
| `/bg <command>` | Run a shell command in the background and stream output to the topic |
| `/jobs` | List background jobs |
| `/kill <job_id>` | Kill a background job |

All other text in non-General topics is passed through to Claude as the prompt — but the bridge scans it for intent first (model switching, cancel, notify mode, cost queries, session control, timeout adjustments) via natural language intent detection.

**Natural language intent detection:**

The bridge intercepts common phrases before forwarding them to Claude:

- **Cancel:** "cancel", "stop", "abort", "never mind", "scratch that"
- **Model switch:** "use opus", "think harder", "fast mode", "switch to sonnet", "back to default"
- **Notify mode:** "stream updates", "quiet mode", "just tell me when done", "no updates"
- **Cost / status queries:** "how much", "show cost", "what is the cost", "total cost", "show status", "session info"
- **Session control:** "close session", "end session", "we are done", "all done", "wrap up"
- **Timeout adjustments:** "give me more time", "extend timeout"

Implementation: `strings.ToLower()` then `strings.Contains()` against a table of known phrases. No regex. The phrases are deliberately specific — a verb of intent ("use", "switch to", "need") paired with a model name or tier keyword — so the detector doesn't misfire on messages that happen to contain "opus" in a different context.

**Model resolution order:** The bridge resolves which model to use for each CLI invocation in this order (first non-null wins):

1. `sessions.model` — topic-level override (set via `/model`, `/haiku`, `/sonnet`, `/opus`, or natural language in the topic)
2. `groups.default_model` — group-level default (set via `/model` in General topic)
3. Hardcoded fallback: `claude-sonnet-4-6`

When a topic-level model is set, the bridge updates the pinned metadata message to reflect the current model.

#### 6. Response Formatter

Converts Claude's output to Telegram-compatible format.

**Markdown → HTML conversion:**
- Claude outputs markdown; Telegram needs HTML (chosen over MarkdownV2 for reliability)
- Convert: `**bold**` → `<b>`, `*italic*` → `<i>`, `` `code` `` → `<code>`, code fences → `<pre><code class="language-X">`, `[text](url)` → `<a href="url">text</a>`
- Escape `<`, `>`, `&` in plain text
- Strip unsupported markdown features gracefully

**Message chunking:**
- Telegram limit: 4096 characters per message
- Split at natural boundaries in priority order: paragraph breaks, code block boundaries, sentence endings
- Never split inside a code block — if a code block exceeds 4096 chars, send it as a document attachment instead
- First chunk is a reply to the user's message; subsequent chunks are standalone in the same topic

**Streaming (progressive updates):**
- Send initial "Thinking..." placeholder message
- Edit the message with new content as Claude streams (debounce: max 1 edit/second to stay under Telegram rate limits)
- On completion, send final formatted message (replacing the streamed version if formatting differs)
- If response exceeds 4096 chars during streaming, stop editing and send new messages for overflow

**Notification modes:**

Per-topic, configurable via `/notify` or natural language ("stream updates", "quiet mode", etc.):

| Mode | Behavior |
|------|----------|
| `live` (default) | Progressively edits one Telegram message as Claude streams (1 s debounce) |
| `summary` | Posts a placeholder, edits to the final response only when done |
| `quiet` | No updates during processing; posts only on completion |

#### 7. Sender

Thin async HTTP client that posts to the proxy's outbound endpoints. Handles:
- Rate limiting: respect Telegram's 1 msg/sec per chat, 20 msg/min per group, ~30 global
- Retry on 429 with `retry_after` from Telegram
- Retry on proxy connection failure with exponential backoff
- Response tracking: store `message_id` of sent messages for subsequent edits

#### 8. Intent Detector

Natural language intent recognition (test-driven examples) that intercepts common user phrases before forwarding to Claude:

- `detectCancelIntent()` — cancel phrases: "cancel", "stop", "abort", "never mind", "scratch that"
- `detectModelChange()` — model switching: "use opus", "switch to sonnet", "back to default", tier escalation ("think harder"), de-escalation ("keep it simple")
- `detectNotifyIntent()` — notification mode: "quiet", "silent", "just tell me when done" → summary; "be quiet", "no updates" → quiet; "show everything", "keep me posted" → live
- `detectCostIntent()` — cost queries: "how much", "what is the cost", "show cost", "total cost"
- `detectStatusIntent()` — status queries: "what are you doing", "show status", "session info", "are you busy"
- `detectCloseIntent()` — session control: "close this session", "end session", "we are done", "all done", "wrap up"
- `detectTimeoutIntent()` — timeout adjustments: "give me more time", "extend timeout"

#### 9. State (SQLite)

```sql
-- Current schema version: 24
-- Migrations are applied sequentially on startup; schema_version prevents re-application.

-- Which groups are registered and their default settings
CREATE TABLE groups (
    chat_id                 INTEGER PRIMARY KEY,
    name                    TEXT,
    cwd                     TEXT NOT NULL,
    default_model           TEXT NOT NULL DEFAULT 'claude-sonnet-4-6',
    max_budget              REAL NOT NULL DEFAULT 5.0,
    timeout_sec             INTEGER NOT NULL DEFAULT 1800,
    permission_mode         TEXT NOT NULL DEFAULT 'acceptEdits',  -- Resolved to CLI flags at spawn (see Security section)
    allowed_tools           TEXT,                              -- JSON array of tool names
    disallowed_tools        TEXT,                              -- JSON array of tool names
    max_subtasks            INTEGER NOT NULL DEFAULT 5,        -- Max concurrent /parallel subtasks
    max_workers             INTEGER NOT NULL DEFAULT 5,        -- Max concurrent spawn_worker
    progress_interval_sec   INTEGER NOT NULL DEFAULT 120,      -- Progress ticker (0 = disabled)
    dispatcher_mode         INTEGER NOT NULL DEFAULT 1,        -- 1 = orchestrator mode, 0 = direct
    transcript_verify       INTEGER NOT NULL DEFAULT 0,        -- 1 = require approval for audio transcription
    created_at              TEXT NOT NULL DEFAULT (datetime('now'))
);

-- Maps each topic to a Claude Code session
CREATE TABLE sessions (
    chat_id               INTEGER NOT NULL,
    thread_id             INTEGER NOT NULL,
    session_id            TEXT NOT NULL,
    cwd                   TEXT NOT NULL,
    model                 TEXT,
    status                TEXT NOT NULL DEFAULT 'active',      -- active, closed, error
    icon_color            INTEGER,                              -- Topic icon color code
    created_at            TEXT NOT NULL DEFAULT (datetime('now')),
    last_active           TEXT NOT NULL DEFAULT (datetime('now')),
    message_count         INTEGER NOT NULL DEFAULT 0,
    pinned_message_id     INTEGER,                              -- Metadata message pinned in topic
    total_cost_usd        REAL NOT NULL DEFAULT 0.0,
    summary               TEXT,                                  -- Session summary generated on close
    notification_mode     TEXT NOT NULL DEFAULT 'live',         -- live, summary, quiet
    timeout_sec           INTEGER NOT NULL DEFAULT 0,           -- Per-topic timeout override
    dispatcher_mode       INTEGER NOT NULL DEFAULT -1,          -- 1 = enabled, 0 = disabled, -1 = use group default
    topic_name            TEXT,                                  -- Forum topic name for /context lookup
    last_from_user_id     INTEGER NOT NULL DEFAULT 0,           -- Last Telegram user to message this session
    PRIMARY KEY (chat_id, thread_id),
    FOREIGN KEY (chat_id) REFERENCES groups(chat_id)
);

-- Authorized Telegram user IDs
CREATE TABLE allowed_users (
    user_id       INTEGER PRIMARY KEY,
    role          TEXT NOT NULL DEFAULT 'user',      -- admin, user
    added_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

-- Tracks sent message IDs for edit-in-place streaming and deduplication
CREATE TABLE sent_messages (
    chat_id       INTEGER NOT NULL,
    thread_id     INTEGER NOT NULL,
    message_id    INTEGER NOT NULL,
    purpose       TEXT NOT NULL,                       -- streaming, response, command, placeholder
    created_at    TEXT NOT NULL DEFAULT (datetime('now')),
    PRIMARY KEY (chat_id, thread_id, message_id)
);

-- Cost tracking per API invocation (from Claude stop-hook transcript)
CREATE TABLE cost_events (
    id                    INTEGER PRIMARY KEY AUTOINCREMENT,
    chat_id               INTEGER NOT NULL,
    thread_id             INTEGER NOT NULL,
    cost_usd              REAL NOT NULL,
    input_tokens          INTEGER NOT NULL DEFAULT 0,
    output_tokens         INTEGER NOT NULL DEFAULT 0,
    cache_read_tokens     INTEGER NOT NULL DEFAULT 0,
    cache_creation_tokens INTEGER NOT NULL DEFAULT 0,
    model                 TEXT NOT NULL,
    from_user_id          INTEGER NOT NULL DEFAULT 0,
    created_at            TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (chat_id, thread_id) REFERENCES sessions(chat_id, thread_id)
);

-- Parallel subtasks spawned by /parallel or SubtaskOrchestrator
CREATE TABLE subtasks (
    id            TEXT PRIMARY KEY,                    -- UUID
    chat_id       INTEGER NOT NULL,
    thread_id     INTEGER NOT NULL,
    parent_msg    INTEGER,                              -- Message ID that spawned this subtask
    prompt        TEXT NOT NULL,
    session_id    TEXT,                                  -- Optional session_id to resume
    status        TEXT NOT NULL DEFAULT 'running',      -- running, complete, error
    result        TEXT,
    error         TEXT,
    started_at    TEXT NOT NULL DEFAULT (datetime('now')),
    finished_at   TEXT,
    FOREIGN KEY (chat_id, thread_id) REFERENCES sessions(chat_id, thread_id)
);

-- Worker processes spawned via spawn_worker synthetic tool
CREATE TABLE workers (
    id           TEXT PRIMARY KEY,                      -- UUID
    chat_id      INTEGER NOT NULL,
    thread_id    INTEGER NOT NULL,
    parent_msg   INTEGER NOT NULL,
    prompt       TEXT NOT NULL,
    session_id   TEXT,
    model        TEXT,
    status       TEXT NOT NULL DEFAULT 'running',      -- running, done, failed
    result       TEXT,
    error        TEXT,
    started_at   TEXT NOT NULL DEFAULT (datetime('now')),
    finished_at  TEXT,
    FOREIGN KEY (chat_id, thread_id) REFERENCES sessions(chat_id, thread_id)
);

-- Background shell jobs spawned via /bg
CREATE TABLE background_jobs (
    id          TEXT PRIMARY KEY,                       -- 8-character hex
    chat_id     INTEGER NOT NULL,
    thread_id   INTEGER NOT NULL,
    command     TEXT NOT NULL,
    status      TEXT NOT NULL DEFAULT 'running',       -- running, complete, error, interrupted
    exit_code   INTEGER,
    started_at  TEXT NOT NULL DEFAULT (datetime('now')),
    finished_at TEXT,
    FOREIGN KEY (chat_id, thread_id) REFERENCES sessions(chat_id, thread_id)
);

-- Reusable context snippets for a chat
CREATE TABLE snippets (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    chat_id    INTEGER NOT NULL,
    name       TEXT NOT NULL,
    content    TEXT NOT NULL,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    UNIQUE(chat_id, name),
    FOREIGN KEY (chat_id) REFERENCES groups(chat_id)
);

-- Conversation messages stored for session restore on loss
CREATE TABLE conversation_messages (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    chat_id    INTEGER NOT NULL,
    thread_id  INTEGER NOT NULL,
    role       TEXT NOT NULL,                            -- user, assistant
    content    TEXT NOT NULL,
    tg_msg_id  INTEGER NOT NULL DEFAULT 0,              -- Telegram message ID (0 for assistant)
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (chat_id, thread_id) REFERENCES sessions(chat_id, thread_id)
);

-- Update deduplication for replay prevention after proxy offset loss
CREATE TABLE processed_updates (
    update_id   INTEGER PRIMARY KEY,
    processed_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

### Security

#### User Authorization

- `allowed_users` table is the allowlist. Only messages from authorized `from_user_id` values are processed.
- `ALLOWED_CHAT_ID`, when non-zero, is an exact chat boundary enforced before user, service, callback, or command routing. A zero value accepts all chats, is logged as a warning, and should be treated as an explicitly open deployment setting.
- `ADMIN_USER_ID` is bootstrapped into `allowed_users` as an admin at startup and remains the administrator authorization source while the process runs. A zero value disables bootstrap access; other admins must already be present in `allowed_users`.
- Admin-only writes are `/cwd <path>`, `/permission <mode>`, `/config <setting> <value>`, `/budget <amount>`, model selection, topic/session creation, close/cancel, timeout, and dispatcher changes. `/sessions`, `/update`, `/adduser`, `/removeuser`, `/users`, and `/usage` are admin-only commands. Their read-only forms remain available to allowed users where documented.
- User-role accounts can send messages and use non-administrative topic preferences, snippets, background-job, and parallel controls. They can inspect current model, permission, timeout, dispatcher, cwd, config, budget, and per-group status, but cannot change those settings.
- Callback queries that approve tools or submit transcripts are administrator-only, even when the user is otherwise allow-listed.
- Unknown users, blocked chats, and non-admin callbacks are silently ignored (no error response to prevent enumeration). Allowed users attempting an admin-only command receive a generic denial without a state change.

#### Input Handling

- User messages are passed to Claude via stdin pipe to the subprocess, never interpolated into shell commands or CLI arguments.
- File paths from Telegram are never used directly — files are saved with generated names in a sandboxed temp directory.

#### Claude Code Permissions

- **Runtime behavior:** The stored `permission_mode` is wired to CLI flags at every Claude spawn site via `resolvePermissionArgs()` in `internal/bridge/session_manager.go` (the source of truth):
  - `bypassPermissions` → `--dangerously-skip-permissions`
  - `acceptEdits`, `plan`, `dontAsk` → `--permission-mode <mode>`
- **Permission modes:** `acceptEdits`, `bypassPermissions`, `plan`, `dontAsk` — configurable per group and per topic via `/permission` or `/config permission_mode`, and applied at the next spawn. New groups created by `/cwd <path>` use the documented Go-side default (`defaultPermissionMode`), `bypassPermissions`; an empty mode also falls back to that value. Only an administrator can change this setting.
- **Spawn sites covered:** topic panes (`session_manager.go`), workers (`worker_pool.go`), `/parallel` subtasks (`subtask_orchestrator.go`), command-driven spawns (`commands.go`), and the service handler (`service_handler.go`).
- `--allowed-tools` and `--disallowed-tools` are configurable per group to restrict what Claude can do.
- **Not implemented:** interactive per-tool approval from Telegram. Only the CLI flag reflects the configured mode — there is no PTY-output prompt detection, so a `plan`-mode approval prompt is never surfaced as an inline keyboard. `SendToolApprovalPrompt` in `sender.go` and the `approve_tool`/`deny_tool` callback handlers exist but are unreachable.

### Topic Lifecycle Management

#### Automatic Registration

When the bridge receives a message for an unknown `(chat_id, thread_id)`:
1. Check if `chat_id` is in the `groups` table. If not, ignore (group must be registered first via `/cwd` in General topic).
2. Create a new session with a generated session ID.
3. Insert into `sessions` table with the group's default `cwd` and `model`.
4. Send an initial context message to Claude including the topic name as task context.

#### Status Tracking via Icon Colors

The bridge updates topic icon colors to reflect session status:

| Status | Color | Hex |
|---|---|---|
| Active (processing) | Light blue | `0x6FB9F0` |
| Complete (closed) | Green | `0x8EEE98` |
| Blocked/waiting | Yellow | `0xFFD67E` |
| Error | Red/orange | `0xFB6F5F` |
| Review needed | Pink | `0xFF93B2` |
| Research/exploration | Purple | `0xCB86DB` |

Updated via `POST /edit_topic` to the proxy when session status changes.

#### Pinned Metadata

On session creation, the bridge pins a message in the topic:

```
Session: abc123
Project: ~/telegram-claude-bridge
Model: claude-sonnet-4-6 (group default)
Started: 2026-04-03 18:30 UTC
```

Updated when settings change (including model override via `/model`, `/haiku`, `/sonnet`, `/opus`). When a topic-level model override is active, the pinned message shows:

```
Model: claude-opus-4-6 (topic override)
```

#### Close/Reopen

- Topic closed in Telegram → bridge marks session as `closed` in SQLite, optionally frees SDK resources.
- Topic reopened → bridge marks session as `active`, resumes via `--resume session_id`.
- `/close` command → bridge closes the topic via proxy (`POST /close_topic`) and marks session closed.

---

## Phase 1: Minimal Viable Bridge

Goal: Send a text message in a Telegram topic, get a Claude response back.

### 1.1 — Telegram Bot Setup
- Create bot via BotFather
- Store token in ExternalSecret on ardenone-cluster
- Create a supergroup with forum mode enabled
- Grant bot admin with `can_manage_topics`

### 1.2 — Proxy MVP
- Go binary (`cmd/proxy/main.go`), stdlib `net/http`
- Long-poll Telegram, expose `/updates`, `/send`, `/edit`, `/health`
- Token from env var (ExternalSecret injection at pod start)
- `FROM scratch` container, deploy to ardenone-cluster via ArgoCD
- Verify: curl from EX44 over Tailscale returns updates

### 1.3 — Bridge MVP
- Go binary (`cmd/bridge/main.go`)
- Poller → Router → Session Manager → Sender pipeline
- SQLite state with `groups` and `sessions` tables (`modernc.org/sqlite`)
- General topic: `/cwd` command to register a group
- Non-General topics: create tmux pane + session on first message, inject into existing pane on subsequent
- PTY manager component: launches/tracks tmux panes in the `telegram-bridge` session (one pane per active topic), injects prompts via bracketed paste, extracts responses via stop-hook file with tmux capture-pane fallback
- Text-only (no media processing)
- No streaming initially — wait for full response from stop-hook or PTY, send as single message (chunked if >4096)
- Single static binary, systemd unit on EX44
- Verify: send message in topic, receive Claude response

### 1.4 — Basic Commands
- `/status`, `/help`, `/cwd`, `/sessions` in General topic
- `/close` to end a session
- User allowlist (single admin user initially)

**Deliverable:** Working text-in, text-out bridge with topic-based conversation isolation.

---

## Phase 2: Streaming and Formatting

### 2.1 — Progressive Streaming
- Monitor PTY output while arriving (after `●` sentinel, before end-of-response separator)
- Extract response text via stop-hook file or tmux capture-pane on each poll tick (~300ms)
- Send placeholder message, edit in-place as new text appears
- Debounce edits to 1/second
- Handle overflow (>4096 chars) by sending new messages

### 2.2 — Response Formatting
- Markdown → HTML converter
- Code-block-aware message chunking
- Oversized code blocks sent as document attachments

### 2.3 — Permission Handling
- **Runtime behavior:** The stored `permission_mode` is resolved to CLI flags by `resolvePermissionArgs()` at every Claude spawn site — `bypassPermissions` → `--dangerously-skip-permissions`, and `acceptEdits` / `plan` / `dontAsk` → `--permission-mode <mode>`.
- The mode is configurable per group and per topic via `/permission` or `/config permission_mode`, and applies to the next spawn.
- Interactive per-tool approval (inline approve/deny keyboard driven by PTY prompt detection) is **not** implemented; only the CLI flag reflects the configured mode.

**Deliverable:** Streamed responses with proper formatting.

---

## Phase 3: Media Processing

### 3.1 — Image Support
- Download photos from proxy
- Resize to ~800px
- Pass to Claude as file attachments
- Send image responses (screenshots, generated diagrams) back via `/send_photo`

### 3.2 — Voice/Audio Support
- Download voice messages and audio files from proxy
- Transcribe via Whisper (turbo model)
- Inject transcription into prompt
- Send transcription back to user for verification before prompting Claude (opt-in via `groups.transcript_verify`)

### 3.3 — Document Support
- Download documents from proxy
- Route to Claude based on file type (text/code/PDF/image → direct, others → notify limitation)
- Send file responses back via `/send_document`

### 3.4 — Video Support (stretch)
- Extract keyframes via ffmpeg
- Extract and transcribe audio
- Combine into multi-modal prompt

**Deliverable:** Full multi-modal input support — images, voice, documents, and optionally video.

---

## Phase 4: Topic Lifecycle and Operations

### 4.1 — Topic Auto-Creation
- `/new [name]` command creates a Telegram topic and registers a session
- Claude can suggest creating a new topic (bridge parses structured output or uses a tool)

### 4.2 — Status Colors
- Update topic icon color based on session state (active/complete/error/blocked)
- Color updated automatically on session events
- `/color [name]` command for manual override

### 4.3 — Pinned Metadata
- Pin session info message on topic creation
- Update on setting changes

### 4.4 — Session Cleanup
- Configurable TTL for inactive sessions (default 7 days)
- Stale sessions marked inactive, topics optionally closed
- `/sessions` command shows age and activity

### 4.5 — Monitoring
- Health check endpoint on bridge (systemd watchdog or HTTP)
- Logging with structured JSON (no secrets in logs)
- Proxy health: `GET /health` checks Telegram polling is active
- Bridge health: proxy reachable + SQLite writable + at least one session resumable
- Reconnection notifications in General topic when bridge recovers from downtime
- Crash-loop admin alerts via `ExecStopPost` hook to `ADMIN_CHAT_ID`

**Deliverable:** Self-managing topic lifecycle with operational visibility.

---

## Phase 5: Multi-User and Advanced Features

### 5.1 — Multi-User Support
- Multiple entries in `allowed_users` with role-based permissions
- Per-user session attribution (track who sent what)
- Admin vs user command separation

### 5.2 — Cross-Topic Context
- `/context <topic>` command to pull summary from another session
- Shared context snippets via `/snippet` and `/snippets` commands
- Context stored in `snippets` table per chat

### 5.3 — Per-Group Configuration
- Different models, budgets, timeouts, permission modes per group
- Stored in `groups` table, managed via General topic commands

### 5.4 — Notification Controls
- Per-topic notification modes (`/notify [mode]` or natural language)
- Three modes: `live` (default, progressive edits), `summary` (placeholder → final), `quiet` (no updates until done)

**Deliverable:** Production-ready multi-user bridge with fine-grained configuration.

---

## Phase 6: TUI Dashboard

### Purpose

A terminal UI that provides real-time visibility into the bridge's operation. Runs in a tmux session on EX44, showing messages in flight, active sessions, command processing, and system health at a glance.

### Technology

- **Language:** Go (same module as bridge)
- **TUI framework:** `charmbracelet/bubbletea` + `charmbracelet/lipgloss` for layout and styling
- **Data source:** Bridge exposes an internal event stream (Unix socket or localhost HTTP SSE) that the TUI consumes. The TUI is a read-only observer — it never modifies bridge state.
- **Binary:** `cmd/dashboard/main.go`, separate binary from the bridge

### Layout

```
┌─ Telegram-Claude Bridge Dashboard ──────────────────────────────────────┐
│                                                                          │
│  ┌─ Active Sessions ─────────────────────┐  ┌─ System Health ─────────┐ │
│  │ #trading-bot   opus   ▶ processing    │  │ Proxy: ✓ 210ms          │ │
│  │ #refactor-api  sonnet   idle 2m       │  │ Bridge: ✓ uptime 4h12m  │ │
│  │ #fix-auth      haiku    idle 15m      │  │ DB: ✓ 6ms               │ │
│  │ #new-feature   sonnet ▶ streaming     │  │ Claude: ✓ installed     │ │
│  │                                       │  │ Telegram: ✓ polling     │ │
│  └───────────────────────────────────────┘  └─────────────────────────┘ │
│                                                                          │
│  ┌─ Messages In Flight ─────────────────────────────────────────────────┐│
│  │ 09:31:02 → #new-feature  @jed "refactor the error handling"         ││
│  │ 09:31:03 ← #new-feature  claude streaming... (1.2s, 340 tokens)     ││
│  │ 09:30:45 ← #trading-bot  claude complete (4.8s, $0.032)             ││
│  │ 09:30:12 → #trading-bot  @jed "add stop-loss logic"                 ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ Command Log ────────────────────────────────────────────────────────┐│
│  │ 09:31:05  /model opus          #new-feature  @jed  → OK             ││
│  │ 09:30:00  /new trading-bot     General       @jed  → created        ││
│  │ 09:28:15  /cwd /home/coding    General       @jed  → set            ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                          │
│  ┌─ Cost Tracker ───────────────────────────────────────────────────────┐│
│  │ Session totals today: $0.48  │  This hour: $0.12  │  Active: 4      ││
│  └──────────────────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────────────┘
```

### Panels

#### Active Sessions
- Lists all sessions with status (processing/streaming/idle/error), model, topic name
- Color-coded: green=idle, blue=processing, yellow=streaming, red=error
- Shows idle duration for inactive sessions
- Sorted by last activity (most recent first)

#### System Health
- Real-time health checks mirroring the bridge's internal health checker
- Proxy latency, bridge uptime, DB response time, Claude CLI availability
- Telegram polling status and last update ID

#### Messages In Flight
- Scrolling log of inbound (→) and outbound (←) messages
- Shows topic name, user, message preview (truncated to terminal width)
- For outbound: streaming progress, token count, cost, duration
- Ring buffer of last ~100 messages

#### Command Log
- Scrolling log of `/commands` processed by the bridge
- Shows command, topic, user, result (OK/error)
- Ring buffer of last ~50 commands

#### Cost Tracker
- Aggregated cost from session `total_cost_usd` fields
- Today's total, current hour, and active session count
- Per-session breakdown available by selecting a session in the Active Sessions panel

### Event Stream

The bridge publishes events to a local Unix socket at `/tmp/telegram-bridge-events.sock` (or configurable path). The event protocol is NDJSON with event types:

```json
{"type":"message_in","timestamp":"...","chat_id":...,"thread_id":...,"topic":"#trading-bot","user":"@jed","preview":"add stop-loss logic"}
{"type":"message_out","timestamp":"...","chat_id":...,"thread_id":...,"topic":"#trading-bot","status":"streaming","tokens":340,"elapsed_ms":1200}
{"type":"message_out","timestamp":"...","chat_id":...,"thread_id":...,"topic":"#trading-bot","status":"complete","tokens":1200,"cost_usd":0.032,"elapsed_ms":4800}
{"type":"command","timestamp":"...","command":"/model","args":"opus","topic":"#new-feature","user":"@jed","result":"ok"}
{"type":"session_update","timestamp":"...","chat_id":...,"thread_id":...,"topic":"#new-feature","status":"active","model":"claude-opus-4-6"}
{"type":"health","timestamp":"...","proxy_ok":true,"proxy_latency_ms":210,"db_ok":true,"db_latency_ms":6}
```

The bridge emits events regardless of whether the TUI is connected. If no listener is present, writes are silently dropped (non-blocking).

### Running

```bash
# In a tmux session
tmux new -s dashboard
./bin/dashboard

# Or with a custom socket path
./bin/dashboard --socket /tmp/telegram-bridge-events.sock
```

The dashboard is optional — the bridge functions identically without it. It's a pure observer for operational visibility.

**Deliverable:** Real-time terminal dashboard for monitoring bridge activity, session state, and costs.

## Phase 7: Foundational Infrastructure for Dispatcher

### Purpose

Prerequisite pieces that the Phase 8 dispatcher architecture depends on. The bridge must support long-running invocations, cancellation, and non-blocking operation before the orchestrator/worker model can work reliably. Phases 7 and 8 are designed together — Phase 7 is the infrastructure layer, Phase 8 is the dispatch layer built on top of it.

**Status of 7.1–7.2:** Implemented (under interactive PTY model). These need revisiting under the interactive PTY model — cancellation now means writing `\x03` (Ctrl-C) to the pane's PTY rather than sending SIGTERM to a subprocess, and timeout means abandoning the PTY read loop and killing the pane.

### 7.1 — In-flight cancellation

**Problem:** A stuck or long-running invocation holds the topic PTY read loop with no escape.

**Solution:** Track the active pane ID in `topicWorker`. A `/cancel` command writes `\x03` (Ctrl-C) to the pane's PTY to interrupt the running Claude turn.

```go
type topicWorker struct {
    ch          chan sessionMsg
    cancel      context.CancelFunc
    activePaneID string   // guarded by activeMu
    activeMu    sync.Mutex
}
```

- Set `activePaneID` when pane is launched; clear it after PTY read loop exits.
- `/cancel [thread_id]` command: acquire `activeMu`, write `\x03` to the pane PTY via `tmux send-keys -t <paneID> C-c`.
- Edit the "Thinking…" placeholder to "⚠️ Cancelled" on cancellation.
- Topic color → red on cancel.

### 7.2 — Extended timeouts + per-topic timeout override

**Problem:** `defaultSessionTimeout = 300` (5 min) is too low for agentic tasks. Per-topic override is missing.

**Changes:**
- Raise `defaultSessionTimeout` from `300` → `1800` (30 min).
- Add `timeout_sec` column to `sessions` table (mirrors `groups.timeout_sec`). Per-topic override takes precedence over group default.
- Add `/timeout [N]` as a topic-level command (currently only group-level via `/config`).
- `N=0` disables the timeout entirely (no `context.WithTimeout`).
- Add `/timeout` to `/help` output.

**Timeout resolution order** (first non-zero wins):
1. `sessions.timeout_sec` — topic-level override
2. `groups.timeout_sec` — group default
3. `defaultSessionTimeout` — hardcoded fallback (1800s)

### 7.3 — Tool-use progress notifications

**Problem:** During long agentic runs the user sees only "Thinking…" with no visibility into what Claude is doing.

**Solution:** Parse `tool_use` and `tool_result` events from the stream-json NDJSON and send interim status messages to the topic.

Stream-json emits `stream_event` lines containing `message_delta` and tool events. Parse:
```json
{"type":"stream_event","event":{"type":"content_block_start","content_block":{"type":"tool_use","name":"Bash","input":{"command":"go test ./..."}}}}
```

Behavior:
- On `tool_use` start: edit the placeholder → `⚙️ Running Bash: \`go test ./...\`` (truncated to 100 chars)
- On `tool_result`: edit → `✓ Bash done (exit 0)` or `✗ Bash failed (exit 1)`
- On final result: replace with full streamed response as now
- Debounce tool notifications at 500ms (faster than text streaming since these are discrete events)
- Long tool commands truncated in the notification but full output still goes to Claude

### 7.4 — Sub-task orchestrator (multi-instance fan-out/fan-in)

**Core feature:** Allow Claude or the user to dispatch multiple parallel interactive Claude instances (each in its own tmux pane) from a single topic, with results funneled back to that topic.

#### SQLite schema addition

```sql
CREATE TABLE subtasks (
    id           TEXT PRIMARY KEY,          -- uuid
    chat_id      INTEGER NOT NULL,
    thread_id    INTEGER NOT NULL,
    parent_msg   INTEGER,                   -- message_id that triggered the subtask
    prompt       TEXT NOT NULL,
    session_id   TEXT,                      -- claude session_id for this subtask
    status       TEXT NOT NULL DEFAULT 'running',  -- running, done, failed, cancelled
    result       TEXT,
    error        TEXT,
    started_at   TEXT NOT NULL DEFAULT (datetime('now')),
    finished_at  TEXT,
    FOREIGN KEY (chat_id, thread_id) REFERENCES sessions(chat_id, thread_id)
);
```

#### SubtaskOrchestrator

```go
type SubtaskOrchestrator struct {
    db      *DB
    sender  *Sender
    ptyMgr  *PTYManager  // manages tmux panes for subtask workers
}

type SubtaskRequest struct {
    ChatID   int64
    ThreadID int64
    MsgID    int64
    Prompts  []string  // one per parallel instance
    Group    *Group
    Session  *Session  // parent session; each subtask gets its own pane
}

func (o *SubtaskOrchestrator) Run(ctx context.Context, req SubtaskRequest)
```

Behavior:
1. For each prompt, insert a `subtasks` row with `status=running`.
2. Spawn a goroutine per prompt; each goroutine launches a fresh tmux pane running `claude` (no `--resume`), injects the prompt via bracketed paste, and scrapes the response via stop-hook or capture-pane.
3. As each goroutine completes, update the `subtasks` row and post the result to the originating topic.
4. Post results as they arrive (fan-in is non-blocking).
5. A final "All N sub-tasks complete" summary is sent when all goroutines exit.

#### Trigger mechanisms

**User-initiated via `/parallel`:**
```
/parallel
Research the three biggest failure modes in distributed SQLite replication.
---
List the top 5 Go libraries for distributed locking with pros/cons.
---
Summarize the WAL mode write amplification problem.
```
Delimiter `---` splits prompts. Up to 5 parallel instances (configurable per group via `/config max_subtasks N`).

**Claude-initiated via tool:**
The bridge exposes a synthetic tool `spawn_subtask` that Claude can call in its stream. When the bridge sees a `tool_use` block with `name="spawn_subtask"`, it:
1. Extracts `{"prompt": "...", "session_inherit": true/false}` from the tool input.
2. Inserts a `subtasks` row.
3. Spawns the sub-task goroutine.
4. Returns a synthetic `tool_result` to Claude's stdin: `{"subtask_id": "...", "status": "dispatched"}`.
5. The sub-task result is posted to the topic when complete.

This lets Claude self-decompose complex tasks into parallel workstreams without the user having to structure the prompt.

#### Resource limits

- Max concurrent subtasks per topic: 5 (configurable)
- Sub-tasks share the group's budget cap
- Sub-task timeout: inherits group `timeout_sec`
- A topic worker is not blocked while sub-tasks run — the worker goroutine exits `processBatch` after dispatching, and sub-task goroutines post back to the topic via `sender` directly

### 7.5 — Background shell job runner

**Problem:** Sometimes the user wants to fire a long-running shell process (deploy, test suite, build) and get notified when it completes without tying up a Claude session.

**`/bg <command>` command:**

```go
type BackgroundJob struct {
    ID        string
    ChatID    int64
    ThreadID  int64
    Command   string
    Cmd       *exec.Cmd
    Status    string // running, done, failed
    StartedAt time.Time
}
```

Behavior:
- `/bg go test ./...` — launches the command in a goroutine under the group's CWD.
- Sends a "⏳ Background job started: `go test ./...`" confirmation immediately.
- Streams stdout/stderr line-by-line back to the topic (same debounce as streaming, 1s).
- On completion: "✓ Job done (exit 0)" or "✗ Job failed (exit 1)" with last N lines of output.
- `/jobs` command lists running background jobs for this topic.
- `/kill <job_id>` sends SIGTERM to a running job.

Background jobs are stored in a `background_jobs` SQLite table for persistence across bridge restarts (partially — running jobs are re-marked as `interrupted` on startup).

```sql
CREATE TABLE background_jobs (
    id          TEXT PRIMARY KEY,
    chat_id     INTEGER NOT NULL,
    thread_id   INTEGER NOT NULL,
    command     TEXT NOT NULL,
    status      TEXT NOT NULL DEFAULT 'running',
    exit_code   INTEGER,
    started_at  TEXT NOT NULL DEFAULT (datetime('now')),
    finished_at TEXT
);
```

### New commands summary

| Command | Context | Action |
|---|---|---|
| `/cancel [thread_id]` | General or topic | Cancel the active Claude invocation for a topic |
| `/timeout [N]` | Topic | View or set timeout for this topic (0 = no timeout) |
| `/parallel` | Topic | Dispatch multi-prompt parallel sub-tasks |
| `/bg <command>` | Topic | Run a shell command in background, stream output back |
| `/jobs` | Topic | List running background jobs for this topic |
| `/kill <job_id>` | Topic | Send SIGTERM to a background job |

### Updated architecture diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Bridge (EX44)                               │
│                                                                      │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────────────────────┐   │
│  │  Poller   │→│   Router     │→│      Session Manager          │   │
│  └──────────┘  └──────────────┘  │                              │   │
│                                  │  TopicWorker (per topic)     │   │
│                                  │  ├─ PTY pane (current)       │   │
│                                  │  └─ SubtaskOrchestrator      │   │
│                                  │       ├─ pane per prompt     │   │
│                                  │       └─ fan-in → sender     │   │
│                                  └──────────────────────────────┘   │
│                                                                      │
│  ┌──────────────────────┐    ┌──────────────────────────────────┐   │
│  │  BackgroundJobRunner  │    │  State (SQLite)                  │   │
│  │  /bg <cmd>           │    │  groups, sessions, subtasks,     │   │
│  │  stdout → topic      │    │  background_jobs, sent_messages  │   │
│  └──────────────────────┘    └──────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

**Deliverable:** Bridge supports long-running agentic tasks via cancellation, higher timeouts, tool-use visibility, parallel sub-task dispatch, and background shell jobs — all routing output back to the originating topic.

---

## Phase 8: Dispatcher Architecture

### Purpose

The bridge is primarily a **dispatcher**, not a pipe. Each topic's Claude session is an **orchestrator** — it understands the user's request, delegates parallelisable sub-tasks to **worker** Claude instances, and responds to the user with progress updates and final synthesis. The bridge is the message bus that routes user messages to the orchestrator, worker spawn requests from the orchestrator to new subprocesses, and worker results back to both the orchestrator context and the Telegram thread.

### Target architecture

```
User message
    │
    ▼
Bridge (dispatcher)
    │  ──── dispatches to ────►  Orchestrator Claude (--resume session_id)
    │                                │  understands request
    │                                │  posts "Starting X workers..." to thread
    │                                │  calls spawn_worker tool N times
    │                                ▼
    │         ┌──────────────────────────────────────┐
    │         │  Worker pool (bridge-managed)              │
    │         │  Worker 1: tmux pane, claude (fresh)       │
    │         │  Worker 2: tmux pane, claude (fresh)       │
    │         │  Worker N: tmux pane, claude (fresh)       │
    │         └──────────────────────────────────────┘
    │                                │
    │         worker completes       │
    │         ├─── post result to Telegram thread
    │         └─── inject result as tool_result into orchestrator stdin
    │                                │
    │                         Orchestrator synthesises
    │                         posts final response to thread
    ▼
Thread receives: progress updates + individual worker results + final synthesis
```

### Orchestrator vs worker

| | Orchestrator | Worker |
|---|---|---|
| Session | Persisted (`--resume session_id`) | Fresh per invocation (no `--resume`) |
| Purpose | Understand, delegate, synthesise, respond to user | Execute one concrete sub-task |
| Model | Configured per topic (default sonnet) | Inherits from orchestrator, or overridden per spawn |
| Result routing | Posts synthesis to thread | Result posted to thread + injected back to orchestrator |
| Spawning | Calls `spawn_worker` tool | Cannot spawn further workers (depth limit 1) |

### 8.1 — Orchestrator system prompt injection

The bridge appends a system prompt to every orchestrator invocation (`--append-system-prompt`) that makes the dispatcher pattern explicit to Claude:

```
You are running as an orchestrator in a Telegram Claude Bridge.
You have access to two bridge-provided tools:

spawn_worker(prompt, model?)
  Dispatches a new headless Claude instance to execute `prompt` independently.
  Returns {worker_id}. The worker result will be delivered to you as a tool_result
  and also posted directly to the Telegram thread.

update_progress(message)
  Posts a status message to the Telegram thread immediately.
  Use this to keep the user informed during long-running work.
  Returns {ok: true}.

Guidelines:
- Use spawn_worker to parallelise independent sub-tasks (research, analysis, code review, etc.)
- Use update_progress when more than ~30 seconds have passed without user-visible output.
- Synthesise worker results into a final response rather than forwarding raw outputs.
- You do not need to spawn workers for simple, fast requests.
```

This is injected via `--append-system-prompt` when `groups.dispatcher_mode = true` (default on, opt-out per group).

### 8.2 — `spawn_worker` synthetic tool

The bridge intercepts `tool_use` blocks with `name="spawn_worker"` from the orchestrator's stream before forwarding them to Claude as `tool_result`. No actual Anthropic tool definition needed — the system prompt description is sufficient for Claude to call it.

**Bridge handling:**
1. Parse `tool_use` block: `{name: "spawn_worker", input: {prompt, model?}}`
2. Insert row into `workers` table (`status=running`)
3. Spawn goroutine: launch fresh tmux pane running `claude` (no `--resume`) with the given prompt, inherit CWD, use specified model or orchestrator default
4. Return `tool_result` immediately: `{worker_id: "uuid", status: "dispatched"}` — orchestrator continues without waiting
5. Worker goroutine on completion:
   - Updates `workers` row to `status=done`
   - Posts worker result to Telegram thread: `⚙️ Worker [N] complete: <truncated result>`
   - Writes worker result into a pending-injection buffer for the orchestrator
6. Next time the user sends a follow-up (or orchestrator posts an update_progress that triggers re-entry), the worker results are injected as additional context prepended to the new prompt

**Schema:**
```sql
CREATE TABLE workers (
    id            TEXT PRIMARY KEY,
    chat_id       INTEGER NOT NULL,
    thread_id     INTEGER NOT NULL,
    parent_msg    INTEGER,
    prompt        TEXT NOT NULL,
    session_id    TEXT,
    model         TEXT,
    status        TEXT NOT NULL DEFAULT 'running',
    result        TEXT,
    error         TEXT,
    started_at    TEXT NOT NULL DEFAULT (datetime('now')),
    finished_at   TEXT
);

ALTER TABLE groups ADD COLUMN dispatcher_mode INTEGER NOT NULL DEFAULT 1;
ALTER TABLE groups ADD COLUMN max_workers INTEGER NOT NULL DEFAULT 5;
```

### 8.3 — `update_progress` synthetic tool

The bridge intercepts `tool_use` blocks with `name="update_progress"` and posts the message immediately to the Telegram thread without invoking any subprocess.

**Bridge handling:**
1. Parse: `{name: "update_progress", input: {message}}`
2. Send `message` to the Telegram thread (new message, not an edit of the placeholder)
3. Return `tool_result`: `{ok: true}` — orchestrator continues immediately

This costs ~0ms and lets the orchestrator drive its own update cadence rather than relying on bridge-side timers.

### 8.4 — Bridge-side progress ticker

Independent of `update_progress` calls, the bridge posts a heartbeat to the thread when a long invocation is running with no output:

- If no Telegram message has been sent for `progress_interval` seconds (default 120s), post: `⏳ Still working… (Xm elapsed)`
- Reset timer on every `flushEdit` or `update_progress` call
- Configurable per group via `groups.progress_interval_sec` (0 = disabled)

This is a safety net for invocations where Claude never calls `update_progress`.

**Schema:**
```sql
ALTER TABLE groups ADD COLUMN progress_interval_sec INTEGER NOT NULL DEFAULT 120;
```

### 8.5 — Worker result injection on next prompt

When the user sends a follow-up message while workers are still running (or just completed), the bridge prepends the worker results to the new prompt before sending to the orchestrator:

```
[Worker results from previous invocation]
Worker 1 (analyze X): <result>
Worker 2 (check Y): <result>

[User message]
<user message text>
```

Workers complete asynchronously — results accumulate in `pendingWorkerResults` map keyed by `(chatID, threadID)`. The next `processBatch` drains and prepends them. This closes the loop: the orchestrator always has access to worker outputs without needing to poll.

### 8.6 — Per-topic dispatcher opt-out

Some topics should remain in direct mode (no system prompt injection, no worker spawning). Add `/dispatch [on|off]` command to toggle `sessions.dispatcher_mode` per topic, overriding the group default.

**Deliverable:** Bridge is a true dispatcher. Orchestrator Claude instances coordinate worker instances. User sees real-time progress updates and individual worker results as they complete, followed by a synthesised final response.

---

## Phase 9: Worker Lifecycle Hardening — COMPLETE (2026-08-21)

### Purpose

Survive bridge crashes without leaking tmux panes, Claude processes, or worker capacity. Tracked by genesis bead `telegram-d580c374`; the driving incident and gap analysis are in `notes/bf-1j7a.md`.

### Background

On 2026-07-06 the bridge crash-looped 55×: the systemd watchdog killed it on transient downstream-health failures, and every claude tmux pane (session or `spawn_worker`) alive at process death was orphaned permanently. tmux escapes the unit's cgroup (confirmed via `cgroup.procs`), in-memory idle-kill timers are lost on restart, and `cleanup.go` never called `KillPane`. `notes/bf-1j7a.md` item 4 ("Stale 'running' Workers After Crash", Critical) named the capacity side of the same failure: workers stuck in `status='running'` forever consume `max_workers` slots.

- [x] 9.1: Decouple systemd watchdog liveness from downstream health checks
- [x] 9.2: Startup tmux reconciliation (kill orphaned panes vs DB state)
- [x] 9.3: cleanup.go becomes PTY-aware (KillPane on inactive sessions + stale running-worker sweep)

### 9.1 — Decouple systemd watchdog liveness from downstream health checks — COMPLETE

`internal/health/watchdog.go`: `Watchdog.ping()` notifies systemd only when the bridge's own `/livez` endpoint answers, and `/livez` deliberately checks nothing downstream (proxy, DB, claude CLI). A flapping proxy can no longer get the unit killed — the crash-loop trigger. Downstream health is still reported via `/health` and health events; it just isn't liveness. (commit `2575adf`, bead `telegram-47ddf6ec`)

### 9.2 — Startup tmux reconciliation against DB state — COMPLETE

The plan called for a one-shot startup pass killing panes with no live DB record. What landed is stronger: `SessionCleanup.sweepOrphanedPanes` (`internal/bridge/cleanup.go`) runs as the first step of every cleanup cycle — including the immediate run at startup — and reconciles tmux → DB, the reverse direction of the stale-worker sweep:

- The live set is `ListRunningWorkers` + `ListActiveSessions` (`internal/bridge/state.go`); worker panes match by `w-{workerID[:8]}-` prefix, session panes by `t{absChatID}-{threadID}`.
- Unmatched panes are reaped after `orphanPaneGracePeriod` (30 s). Worker pane names embed their UnixNano creation timestamp, so a pane leaked by a crash is reclaimable on the first cycle after restart; session pane names carry no timestamp, so their grace starts at first observation by this process.
- `PTYManager.managedPanes` / `PaneManaged` protects transient panes this process intentionally owns but that have no DB row yet — the window between tmux window creation and the SQLite INSERT committing.

(commits `761815a`, `4eac4f5`; bead `telegram-5e290366`)

Historical note: `notes/bf-2qwv.md` documents a `ReconcileOrphans` implementation at `pty_manager.go` "lines 605-709" as already complete. That code never existed on `main` (`git log -S` finds no committed implementation — the note described an uncommitted working tree). The periodic sweep above is what actually shipped and supersedes the one-shot design.

### 9.3 — PTY-aware cleanup: KillPane on inactive sessions + stale running-worker sweep — COMPLETE

**KillPane in `SessionCleanup.MarkInactive`** (`cleanup.go`): the status update and pane kill happen inside one transaction — `UPDATE sessions SET status='inactive'`, then `ptyMgr.KillPane("telegram-bridge:t{absChatID}-{threadID}")`, then commit. A KillPane failure is logged and non-fatal; the pane is usually already dead, which is exactly the crash case. The production stale-session path is the equivalent inline sequence in `runCleanup` (7-day TTL): summary posted and stored → `SetSessionStatus("inactive")` → `KillPane` → topic color → optional topic close.

**Stale worker sweep** (`sweepStaleWorkers`, `cleanup.go`): independent of the 7-day session TTL, on the same ticker. `ListStaleWorkers(ctx, workerTTL)` selects workers with `status='running'` and `started_at` older than the TTL; for each, the sweep finds the pane by `w-{workerID[:8]}-` prefix among live tmux windows, kills it, and force-fails the row with `error = "Force-failed: exceeded worker TTL after bridge restart or crash"`. Wired in `cmd/bridge/main.go` via `NewSessionCleanup(..., bridge.DefaultWorkerTTL)`; the first cycle runs immediately at startup, so a restart bounds a stale worker's lifetime at TTL + startup, not "forever".

`DefaultWorkerTTL = 10 * time.Minute` (`cleanup.go`) is deliberately far below the session TTL: it is a crash-recovery ceiling, not a workload timeout — normal worker completion goes through the WorkerPool's own finish path.

**How this closes the "Stale 'running' Workers After Crash" gap** (`notes/bf-1j7a.md` item 4, Critical): after a SIGKILL, worker rows previously stayed `running` forever, so `CountRunningWorkers` permanently consumed `max_workers` (eventually zero capacity), and their panes kept real claude processes alive outside the unit's cgroup. The sweep now transitions those rows to `failed` (capacity freed) and kills their panes (processes reaped) within one TTL of the crash; the 9.2 orphan sweep additionally reaps panes whose rows never existed or were already deleted.

Landed incrementally: KillPane-on-inactive + sweep (`9c806da`; beads `telegram-a5616d11`, `telegram-b32bc8c4`, `telegram-2bd107da`), `DefaultWorkerTTL` naming (`a4c6b64`), orphan-pane sweep (`761815a`), `ListStaleSessions` scan fix (`d6f0fd2`), full-cycle and sweep tests (`7b5b305`; bead `telegram-075211ac`).

### Decision record

No separate ADR was created. The Phase 9 beads reference "ADR 0001 in `docs/adr/`", but that directory and document were never created — the decision record is this section, genesis bead `telegram-d580c374`, and `notes/bf-1j7a.md`. (plan.md's existing ADR-001, the 2026-07-20 self-update deploy worktree, is an unrelated decision that took the 0001 slot in this file.)

### Retrospective

What worked:

- Two complementary sweep directions with the DB as the authority — DB→tmux (`sweepStaleWorkers`) for stale rows, tmux→DB (`sweepOrphanedPanes`) for orphan panes — each backstops the other's blind spot, so neither a lost row nor a lost pane survives a cycle.
- Grace period + `managedPanes` tracking, so the reaper never races pane creation against INSERT commit.
- Worker pane names embedding their creation timestamp — old worker panes age out with no first-seen state to maintain.
- Non-fatal, idempotent KillPane — "pane may already be dead" is the normal post-crash case, not an error worth failing a transaction over.

What didn't:

- **The sweep shipped dead and nobody noticed.** Migrations 21 and 23 added `topic_name` and `last_from_user_id` to `sessions`; every other session SELECT was updated to scan 18 columns, `ListStaleSessions` still selected 16. Every call failed with `sql: expected 16 destination arguments in Scan, not 18`, `runCleanup` logged the error and returned, and cleanup did nothing — indistinguishable from "nothing stale" unless you read the logs. It surfaced only when `7b5b305` wrote the first full-cycle test (`d6f0fd2` fixed it). Lesson: fail-by-early-return cleanup needs an end-to-end cycle test; unit tests of the helpers cannot see a broken query.
- **A completion claim verified against a working tree, not `main`.** The bf-2qwv note asserted 9.2 was "already fully implemented" based on code that existed only locally and was never committed. Lesson: verify "already done" against committed history.
- Worker-pane prefix matching is coarse: worker IDs are `worker_{threadID}_{nanotime}`, so the 8-char prefix mostly encodes the thread's leading digits, and panes of workers from different threads can share a prefix. Harmless in effect — every prefix-matched pane in a sweep belongs to a stale worker and dies that cycle — but exact matching would be cleaner.

### Residual limitations (resolved out of 9.3, non-blocking)

- `MarkInactive` has no production caller — `runCleanup` inlines the equivalent sequence. Either route the stale-session loop through it or drop the helper; until then it is test-only surface.
- `DefaultWorkerTTL` is a compile-time constant, not per-group config like the session TTL. Correct for a crash-recovery ceiling; revisit only if a real workload needs workers legitimately running longer than 10 minutes across a bridge restart.
- Pane matching could use full worker IDs (pane names would need to carry them) instead of 8-char prefixes.

**Deliverable:** Crashes no longer leak panes, processes, or worker capacity; cleanup is PTY-aware in both directions.

---

## Additional Implemented Features

The following features were implemented during development but were not part of the original plan:

### Natural Language Intent Detection (Beyond Model Switching)

Beyond the planned model switching intents, the bridge now detects and handles:

- **Cancel phrases:** "cancel", "stop", "abort", "never mind", "scratch that" → triggers `/cancel`
- **Notification mode intents:** "quiet mode", "silent", "just tell me when done" → summary mode; "be quiet", "no updates" → quiet mode; "show everything", "keep me posted" → live mode
- **Cost/status queries:** "how much", "show cost", "what is the cost", "total cost", "show status", "session info" → triggers `/cost` or `/info`
- **Session control:** "close session", "end session", "we are done", "all done", "wrap up" → triggers `/close`
- **Timeout adjustments:** "give me more time", "extend timeout" → triggers `/timeout` increase

### Per-Topic Cost Tracking and Budget

- `/cost` command shows detailed cost breakdown (group total, daily trend, per-topic, per-user)
- `/budget [usd]` command sets max budget per session
- Cost tracked via `cost_events` table with token counts and per-user attribution
- Works in interactive mode (originally noted as unavailable)

### Conversation History Restore on Session Loss

- `conversation_messages` table stores last 40 messages per topic
- On session loss or restart, history is restored to maintain context
- Independent of Claude's own session storage for resilience

### Crash-Loop Admin Alerts

- `ExecStopPost` systemd hook sends alerts to `ADMIN_CHAT_ID` on crash
- Prevents silent failures in production

### Transcript Verification Opt-In

- `transcript_verify` group setting requires user approval before sending audio transcription to Claude
- Prevents accidental cost from voice messages

### Topic Icon Color Manual Control

- `/color [name]` command for manual override of topic icon color
- Colors: active, complete, blocked, error, review, research

### Context Snippets

- `/snippet <name> <content>` saves reusable context snippets
- `/snippets` lists saved snippets for a chat
- Stored in `snippets` table per chat

---

## Self-Updating

Both components update themselves from the repo without manual intervention.

### Bridge (EX44)

The bridge binary includes a self-update mechanism:

1. **Check:** On a configurable interval (default: 5 minutes), the bridge calls `git -C <repo-path> fetch origin main --dry-run` to check for new commits.
2. **Pull:** If new commits exist, run `git -C <repo-path> pull origin main`.
3. **Build:** Run `go build -o <tmp-path> ./cmd/bridge/` in the repo directory.
4. **Swap:** Replace the running binary: rename the new binary over the current one.
5. **Restart:** The bridge exec's itself (or signals systemd to restart via `systemctl restart telegram-bridge`). Active Claude subprocesses are allowed to finish before shutdown (graceful drain with configurable timeout).
6. **Notify:** Post a message to each group's General topic: `Bridge updated to <commit-hash> — <commit-subject>`.
7. **Rollback:** If the new binary fails to start (systemd detects crash within `RestartSec`), systemd's `StartLimitBurst` prevents restart loops. The admin is notified via Telegram (the proxy is still running and can relay a hardcoded alert). Manual rollback: `git revert` + push triggers the next update cycle.

The update check can also be triggered manually via `/update` command (admin only).

**Systemd integration:**

```ini
[Service]
ExecStart=/home/coding/telegram-claude-bridge/bin/bridge
Restart=on-failure
RestartSec=5
StartLimitBurst=3
StartLimitIntervalSec=60
```

If the bridge crashes 3 times within 60 seconds after an update, systemd stops restarting. This prevents a bad build from looping.

### Proxy (ardenone-cluster)

The proxy updates via the existing GitOps pipeline:

1. **CI builds a new container image** on push to `main` via the `telegram-claude-bridge-build` Argo WorkflowTemplate on the `iad-ci` cluster (declarative-config/k8s/iad-ci/argo-workflows/telegram-claude-bridge-workflowtemplate.yml). *(2026-12-07: iad-ci is retired; this build is NEEDS-PORT to the ardenone-cluster Argo Workflows `ci` lane, tracked by `declarat-33d4f455`.)* The workflow runs `go test`, builds proxy and dashboard images with kaniko, auto-bumps VERSION, and updates declarative-config manifests.
2. Image pushed to container registry
3. Manifest in `declarative-config` references the new image tag (updated by CI workflow)
4. ArgoCD syncs the updated manifest → rolling restart of the proxy pod

**Note:** GitHub Actions are disabled repo-wide (`.github/workflows/ci.yml.disabled`). All CI/CD runs on the internal Argo Workflows cluster, not on GitHub's infrastructure.

No self-update logic in the proxy binary — ArgoCD handles it. This is consistent with how all other workloads on ardenone-cluster deploy.

### Versioning

Both components follow semver (`MAJOR.MINOR.PATCH`). The version is embedded at build time via Go linker flags:

```go
// Set at build time
var (
    Version   = "dev"
    CommitSHA = "unknown"
    BuildDate = "unknown"
)
```

```bash
go build -ldflags "-X main.Version=0.3.1 -X main.CommitSHA=$(git rev-parse --short HEAD) -X main.BuildDate=$(date -u +%Y-%m-%dT%H:%M:%SZ)" ./cmd/bridge/
```

Version source of truth: git tags (`v0.1.0`, `v0.2.0`, etc.). The self-update build step reads the latest tag reachable from `main` via `git describe --tags --always` and injects it.

**`/version` command output:**

```
Bridge: v0.3.1 (abc1234) built 2026-04-03T18:30:00Z
Proxy:  v0.3.1 (def5678) uptime 4h12m
Contract: 1.0
```

The bridge queries the proxy's `/health` endpoint (which returns `contract_version` and can be extended with `version` and `commit`) to display the proxy version alongside its own.

**Version bump convention:**
- `PATCH` — bug fixes, dependency updates, minor behavior changes
- `MINOR` — new commands, new media types, new features
- `MAJOR` — breaking data contract changes (proxy ↔ bridge API), SQLite schema changes that aren't auto-migratable

### Update Safety

- **Bridge:** The build happens locally on EX44 using the same Go toolchain that built the original. No downloading pre-built binaries from external sources.
- **No auto-update on tag/release-only branches** — updates track `main` directly since this is a single-operator system.
- **Build failure is a no-op** — if `go build` fails, the bridge logs the error, notifies via Telegram, and continues running the current binary.
- **SQLite migrations:** If an update includes schema changes, the bridge runs migrations on startup before accepting messages. Migrations are idempotent and forward-only.

---

## Deployment Summary

| Component | Where | How | Config Source |
|---|---|---|---|
| Proxy | ardenone-cluster, `telegram-bridge` namespace | Deployment via ArgoCD, `FROM scratch` ~10MB image | `declarative-config` repo |
| Bridge | Hetzner EX44 | Single Go binary, systemd unit, self-updating from git | Local config file + SQLite |
| Bot token | ExternalSecret-managed Secret on ardenone-cluster | Fetched at proxy startup via ExternalSecret operator | `declarative-config/k8s/ardenone-cluster/telegram-bridge/external-secret.yml` |
| Manifests | `declarative-config` repo | GitOps via ArgoCD | `k8s/ardenone-cluster/telegram-bridge/` |
| Source | `telegram-claude-bridge` repo | Go monorepo: `cmd/proxy/`, `cmd/bridge/` | This repo |

---

## Open Decisions

| Decision | Options | Resolution | Notes |
|---|---|---|---|---|
| Proxy language | Go | **Decided: Go** | Same language as bridge, single binary, minimal container |
| Bridge language | Go | **Decided: Go** | See language evaluation below |
| Claude integration | Interactive CLI via PTY | **Decided: Interactive CLI** | `claude` in interactive mode (no `-p`), one persistent tmux pane per topic within the `telegram-bridge` session. Prompt injection via bracketed paste, response extraction via stop-hook file with tmux capture-pane fallback. Subscription billing (not API credits). `--resume` for session continuity on pane restart. |
| Message format proxy→bridge | Normalized envelope vs raw Telegram JSON | Normalized | Keeps bridge decoupled from Telegram API specifics, proxy handles schema changes |
| Media transfer proxy→bridge | Inline in update vs separate `/file` endpoint | Separate `/file` | Keeps update payloads small, avoids large base64 blobs |
| Whisper model | turbo vs base vs small | turbo | Best accuracy-to-speed ratio |
| Private chat topics | Support vs groups only | Groups only (initially) | Bot API 9.4 supports private chat topics, but groups are the primary use case |
| Response format | HTML vs MarkdownV2 | HTML | MarkdownV2 escaping is unreliable — universal consensus from existing implementations |
| Permission mode | plan vs acceptEdits vs dontAsk | acceptEdits (`groups.permission_mode` default) | **Decided and wired.** `resolvePermissionArgs()` maps the configured mode to CLI flags at every spawn site: `bypassPermissions` → `--dangerously-skip-permissions`, others → `--permission-mode <mode>`. Interactive per-tool approval from Telegram remains unimplemented. |

---

## Language Evaluation

The bridge and proxy are fundamentally I/O-bound glue: HTTP client, subprocess management, NDJSON line parsing, and SQLite. The language needs strong async I/O, reliable subprocess streaming, and minimal operational overhead.

### Candidates

#### Go

**Strengths:**
- Goroutines map 1:1 to the concurrency model: one goroutine per topic polling Claude subprocess stdout, one for the proxy HTTP poll loop, one per pending send. No callback chains or async/await coloring.
- `os/exec` provides first-class subprocess management with `cmd.StdoutPipe()` returning an `io.Reader` — NDJSON line scanning is `bufio.NewScanner(pipe)` in a loop.
- `net/http` client and server in stdlib — no third-party HTTP library needed for either component.
- `database/sql` with `modernc.org/sqlite` (pure Go SQLite, no CGo) — single binary with no system dependencies.
- Compiles to a single static binary. Deploy to EX44 is `scp` + `systemctl restart`. Container for the proxy is a `FROM scratch` image at ~10MB.
- Memory footprint is minimal (~10-20MB for the bridge). Relevant on the proxy side where resource limits are 64Mi.
- `encoding/json` handles all serialization. `json.Decoder` with `Token()` for streaming JSON parsing.
- Error handling is explicit — no hidden exceptions from subprocess or HTTP failures.
- Whisper and ffmpeg are invoked as CLI subprocesses regardless of language, so no Python library advantage.

**Weaknesses:**
- No REPL for quick iteration during development.
- Verbose error handling boilerplate.
- JSON struct tags are slightly more ceremony than dynamic languages.

#### Python

**Strengths:**
- Fastest to prototype. `asyncio.create_subprocess_exec` for Claude CLI, `aiohttp` for HTTP, `aiosqlite` for SQLite.
- Whisper can be imported as a library (`import whisper`) rather than shelled out — lower latency for transcription.
- Largest ecosystem of Telegram bot libraries (`python-telegram-bot`, `aiogram`, `telethon`).
- Most existing implementations in the research survey are Python.

**Weaknesses:**
- Runtime dependency: Python 3.11+, pip, virtualenv. Must be maintained on EX44 alongside system Python.
- Async subprocess streaming in Python requires careful handling of `asyncio.StreamReader` — easy to deadlock on large stdout/stderr buffers.
- `asyncio` function coloring: every function in the call chain must be async. Mixing sync and async (e.g., SQLite without aiosqlite) blocks the event loop.
- Higher memory footprint (~50-100MB with dependencies loaded).
- Dependency management (pip, requirements.txt or pyproject.toml) is more fragile than a compiled binary.
- Containerizing Python is heavier (~200MB+ image with dependencies).

#### TypeScript (Node.js / Bun)

**Strengths:**
- Good async primitives (`child_process.spawn` with stream events, `fetch` for HTTP).
- Several surveyed implementations use TypeScript (the official Anthropic Telegram plugin runs on Bun).
- Strong typing with TypeScript catches contract mismatches at compile time.
- npm ecosystem has Telegram bot libraries (`telegraf`, `grammy`).

**Weaknesses:**
- Runtime dependency: Node.js or Bun must be installed and maintained on EX44.
- `child_process` subprocess streaming is callback-based, slightly less ergonomic than Go's `io.Reader`.
- `better-sqlite3` (native addon) requires build tools; `sql.js` (WASM) is slower.
- Heavier container images than Go.
- npm dependency tree adds supply chain surface area.

#### Rust

**Strengths:**
- Performance and memory safety. `tokio::process::Command` for async subprocess. Single binary like Go.
- Excellent error handling with `Result<T, E>`.

**Weaknesses:**
- Significantly more development time for what is I/O-bound glue code.
- Async Rust has a steeper learning curve (lifetimes + async = complexity).
- Compile times are slow for iteration speed.
- Overkill — the bridge is not compute-bound, and the safety guarantees don't add much over Go for this workload.

### Decision Matrix

| Criterion | Go | Python | TypeScript | Rust |
|---|---|---|---|---|
| Subprocess streaming | `os/exec` + `bufio.Scanner` — excellent | `asyncio.create_subprocess_exec` — good, deadlock risk | `child_process.spawn` — good, callback-based | `tokio::process` — excellent |
| HTTP client/server | stdlib `net/http` — no deps | `aiohttp` — third-party | `fetch` / `express` — third-party | `reqwest` / `axum` — third-party |
| SQLite | `modernc.org/sqlite` pure Go — no CGo | `aiosqlite` — third-party | `better-sqlite3` — native addon | `rusqlite` — C binding |
| JSON/NDJSON parsing | `encoding/json` stdlib | `json` stdlib | `JSON.parse` built-in | `serde_json` — third-party |
| Binary/deployment | Single static binary, `FROM scratch` | Virtualenv + pip + runtime | Node/Bun runtime + node_modules | Single static binary |
| Memory footprint | ~10-20MB | ~50-100MB | ~40-80MB | ~5-15MB |
| Container size | ~10MB | ~200MB+ | ~150MB+ | ~10MB |
| Development speed | Moderate | Fast | Moderate | Slow |
| Operational overhead | Minimal — just the binary | Runtime + deps to maintain | Runtime + deps to maintain | Minimal — just the binary |
| Concurrency model | Goroutines — natural fit | asyncio — function coloring | Event loop — natural fit | Tokio — steeper learning curve |
| Whisper/ffmpeg | Shell out (same as all others) | Can import as library | Shell out | Shell out |

### Recommendation: Go

The bridge is subprocess management + HTTP + SQLite + NDJSON parsing. Go's stdlib covers all of these without third-party dependencies. Single binary deployment eliminates runtime management on EX44. The proxy is the same workload at smaller scale, so both components share a language, build system, and deployment model.

Whisper is the one area where Python has an advantage (library import vs CLI). But Whisper-as-CLI (`whisper` command or `faster-whisper` CLI) is well-supported and avoids coupling the bridge to Python's runtime. The latency difference (subprocess spawn vs library call) is negligible compared to transcription time itself.

The bridge and proxy share a Go module (monorepo with `cmd/proxy/` and `cmd/bridge/`), build to two binaries, and deploy independently.

---

## Risk Register

| Risk | Impact | Mitigation |
|---|---|---|
| Proxy pod restart loses polling state | Missed messages | Persist `OFFSET_FILE_PATH` on a ConfigMap or PV; the proxy acknowledges Telegram upstream and can recover only the retained bridge-facing buffer |
| Claude session corruption | Lost conversation context | Sessions are stateless from bridge perspective — create new session, close old topic |
| Whisper transcription errors | Garbled prompts | Send transcription to user for verification before prompting Claude (opt-in via `transcript_verify`) |
| Telegram rate limiting (429) | Delayed responses | Respect `retry_after`, debounce edits, queue sends per chat |
| Long-running Claude prompts | Telegram typing indicator expires (5s) | Re-send `sendChatAction` every 4 seconds during processing |
| SQLite corruption on EX44 | Lost routing state | WAL mode, regular backups, sessions recoverable from Claude Code's own session storage |
| Proxy unreachable (Tailscale disruption) | Bridge can't send/receive | Exponential backoff retry, notification on recovery, messages queued locally |
| Token leak via Claude Code output | Bot token exposed | Impossible by design — token never reaches EX44 |
| PTY screen scraping fragility | Response extraction breaks on claude UI changes | Pin sentinel characters (`●`, `────`) and test on each claude update; fall back to stop-hook file extraction |
| tmux session missing on bridge restart | All warm panes lost | Expected and safe — dynamic model means panes are ephemeral; on next message the bridge does a cold resume via `--resume <session_id>`; no manual recovery needed |
| claude interactive mode UI changes | Bracketed paste or startup behavior changes break injection | Keep PTY integration logic isolated in PTYManager; sentinel + timing constants are the fragile surface — document and test them; the bridge runs a bounded startup canary (and an optional periodic canary) that alerts `ADMIN_CHAT_ID` on extraction drift |

---

## ADR-001: 2026-07-20 — Self-update must run from a dedicated deploy worktree, not the shared NEEDLE dev checkout

### Context

The bridge self-updates by shelling out to `git` against `REPO_PATH` (`internal/updater/updater.go`), which in production is set to `/home/coding/telegram-claude-bridge` — the exact same directory that NEEDLE worker agents use as their live development worktree for this repo. Before building a new binary, `checkAndUpdate()` calls `hasUncommittedChanges()`, which runs `git status --porcelain` against that directory and aborts the whole check if anything beyond `.beads/` or `.needle-predispatch-sha` is dirty.

In practice this directory is essentially never clean. As of 2026-07-20 the working tree has 8 modified tracked files and 8 untracked `*_test.go` files, and there are 6 beads (`bf-7wrz`, `bf-dozd`, `bf-4n7h`, `bf-140j`, `bf-3jxi`, `bf-5tzn`) `in_progress` against this exact checkout — i.e. this is a routine, expected state for the repo, not an anomaly.

Live evidence from the running systemd unit (`journalctl --user -u telegram-claude-bridge`) confirms the resulting production impact: the last successful self-update was **2026-07-06 11:10** (commit `0865036`). Since then, `[updater] skipping update: uncommitted changes in repo` has logged **3,796 times** through 2026-07-20, roughly one skipped check every 5 minutes for **14 straight days**, while `main` on Forgejo/GitHub has advanced 50+ commits past what the running binary was built from. Self-update has not merely degraded — it has been completely inert for two weeks, silently, with no alert (the only signal is a repeating INFO-level log line nobody was watching).

The `hasUncommittedChanges()` exclusion list already special-cases `.beads/` and `.needle-predispatch-sha` — a prior fix attempt for the same symptom that only addressed beads-workspace churn, not the far more common case of in-progress source/test edits from concurrent NEEDLE workers.

### Decision

Give the updater its own dedicated, otherwise-untouched checkout, isolated from the shared dev worktree:

1. Create a linked `git worktree` for deploy purposes only (e.g. `/home/coding/.telegram-claude-bridge-deploy`), sharing the same `.git` object store as the dev checkout but with its own independent working tree and index.
2. Point `Updater.Config.RepoPath` (and the systemd unit's `BINARY_PATH`/`ExecStart`) at the deploy worktree instead of the shared dev directory. `REPO_PATH` in the unit's environment file changes accordingly.
3. Nothing except the updater's own `git fetch` / `git pull` / `go build` sequence ever writes to the deploy worktree, so `git status --porcelain` there is clean by construction — the `.beads/` / `.needle-predispatch-sha` allowlist in `hasUncommittedChanges()` becomes unnecessary and can be deleted, tightening the check back to "any diff at all blocks the update."
4. The dev worktree at `/home/coding/telegram-claude-bridge` keeps working exactly as it does today for NEEDLE workers and interactive use — this change is additive and confined to the updater's `RepoPath`.

### Alternatives Considered

- **Do nothing.** Rejected — this is the status quo and has already produced a measured 14-day (and counting) update outage with 3,796 silent skips.
- **Extend the `hasUncommittedChanges()` allowlist to also ignore test-file or `internal/**` diffs.** Rejected — turns the safety check into a fragile allowlist that could ship a build from a tree with real, non-test uncommitted changes (breaking the "binary matches HEAD" reproducibility guarantee the check exists to protect), and would need constant upkeep as new file patterns show up.
- **Have the updater `git stash`/`git clean` the shared dev worktree before building.** Rejected — actively unsafe. This worktree currently has 6 beads `in_progress` under live NEEDLE workers; stashing or cleaning their uncommitted edits out from under them violates this workspace's rule against touching another agent's in-progress work, and risks silent data loss (see `feedback_git_add_intent_to_add_gotcha` in workspace memory for a related near-miss).
- **Fresh `git clone` into a throwaway temp dir on every 5-minute check.** Rejected in favor of a linked worktree — a full clone re-transfers and re-writes the whole object store every cycle for no benefit over a worktree, which shares objects and only needs `fetch`.
- **Move the bridge off bare-metal self-update entirely onto a CI-built artifact (Argo Workflows / iad-ci, matching most other repos in this fleet).** Rejected for now — the bridge is deliberately a single bare-metal systemd process bound to `tmux`, the `claude` CLI, and this host's Anthropic subscription session (see "Language Evaluation" / "Claude integration" decision above); it isn't a containerizable artifact under the current architecture. Worth revisiting only if that changes.

### Consequences

- Self-update becomes independent of how dirty the shared dev worktree is at any given moment — it resumes working deterministically the next time `main` advances, regardless of concurrent NEEDLE activity.
- `hasUncommittedChanges()` simplifies back to an unconditional porcelain check, removing a special-case that was already proven insufficient.
- One-time migration cost: create the deploy worktree, update the systemd unit's environment file (`REPO_PATH`, `BINARY_PATH`) and confirm the watchdog/health-check path still resolves the new binary location correctly.
- A second on-disk copy of the repo (~13 MB) plus its own `bin/` build output; negligible on EX44.
- Does not by itself add rollback-on-bad-build protection or an active alert if updates stall again — those are tracked separately (see beads filed alongside this ADR, labeled `artifact-improvement`).
