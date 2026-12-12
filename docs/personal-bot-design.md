# Personal bot layer: design

Status: proposal. No part of this document is implemented. It applies to
the self-hosted core. A hosted cell runs the same code
([cloud-design.md](cloud-design.md)). This document replaces the trigger
table of [cloud-own-compute.md §6.2](cloud-own-compute.md#62-trigger-layer)
for the core.

Terms: the **host** is the `lydiabox up` process and its children (the
trusted control plane). The **VM** is the agent machine of a tenant. A
**harness** is one of the five coding agents
([design.md §4.4](design.md#44-magpie-integration--multi-harness-sessions-internalmagpie--internalharness)).
A **turn** is one prompt and the work of the harness until it stops. An
**event** is a reason to start a turn without a person in the web UI: a
schedule, a chat message, or a webhook.

## 1. Present system and the gap

LydiaBox is a personal agent workstation. It is not a personal bot:

- Only a person in the web UI or the API can start work. There is no
  scheduler, webhook, or chat channel.
- Connectors are tools for the agent (`github_*`, `gdrive_*`, `notion_*`,
  `slack_*`). The Slack connector sends and searches; it does not receive.
- Each session starts with no knowledge of earlier sessions. Each harness
  has its own memory format, and they do not share it.
- A session is one task. There is no conversation that continues for
  months.
- The agent cannot tell the user that a task is complete when the web UI
  is closed.
- The managed instruction block
  ([internal/magpie/wire/instructions.go](../internal/magpie/wire/instructions.go))
  describes tools only. It has no persona and no user preferences.

The agent loop is not the gap. The loop of a coding harness, with its
tools, skills, and MCP servers, is sufficient for a personal bot. The gap
is the layer around the harness.

## 2. Goals and rules

Goals:

1. The user sends a message from a chat application and gets the answer
   there.
2. The agent does work at a set time, or again and again, with no open
   browser.
3. The agent keeps knowledge about the user across sessions and across
   harnesses.
4. The agent tells the user when work is complete or when it needs a
   decision.

Rules (not open for trade-offs):

1. **The VM sleeps when there is no work.** No part of the bot keeps the
   VM running while it waits. All timers and all channel connections are
   on the host.
2. **Every capability works in all five harnesses.** The delivery can be
   an MCP tool, a CLI, or an instruction file, but the result must be the
   same in each harness.
3. **Channel tokens stay on the host**, encrypted with the master key, as
   the connector tokens are
   ([design.md §4.6](design.md#46-zero-trust-connectors-internalconnector)).
4. **One static binary.** The host part is Go in this repository, with
   `CGO_ENABLED=0`. The host does not run a second agent framework.
5. **Tenant parameter.** Each new service accepts `tenantID`.

## 3. Open-source projects that were examined

Examined in December 2026 from the public documentation of each project.
All four have the MIT license.

| Project | Language | Agent loop | Can it drive an external harness | Notes |
| :--- | :--- | :--- | :--- | :--- |
| [OpenClaw](https://github.com/openclaw/openclaw) | TypeScript on Node | Own loop | Yes: `claude-cli` and `codex` runtimes, and other harnesses through ACP with [acpx](https://github.com/openclaw/acpx) | Most channels; a gateway process that must always run |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Python | Own loop | No; it is an ACP server only | Strongest memory: `MEMORY.md`, `USER.md`, and full-text search of earlier sessions |
| [NanoClaw](https://github.com/nanocoai/nanoclaw) | Node host, Bun in containers | Claude Agent SDK; Codex, OpenCode, and Cursor as additions | Yes, with its own runner | A host router and one container for each session; customization is a fork |
| [nanobot](https://github.com/HKUDS/nanobot) | Python | Own loop | Not stated | Small core |

Decision: do not integrate one of them. Reasons:

- Each project has a gateway that holds the channel connections and the
  timers, and it must always run. In the VM, it stops when the VM pauses
  (rule 1). On the host, it is a large program with third-party skills in
  the trusted control plane (rule 4).
- Hermes Agent and nanobot use their own loop. They cannot give a message
  to Claude Code or Codex (rule 2).
- NanoClaw operates its own containers. This is a second VM manager.

What this design takes from them:

- The gateway shape of OpenClaw: all entries go to one router, and the
  router selects the session.
- The pairing of unknown senders from OpenClaw (section 6.3).
- The memory files of Hermes Agent (section 8).
- The queue between router and agent from NanoClaw (section 5).

Cost of the decision: fewer channels. WhatsApp, iMessage, and Signal need
a bridge program that always runs. They are not in the first phases.

## 4. Architecture

```
schedule ─┐
channel  ─┼─> host: event queue ─> wake VM, hold `task` lease
webhook  ─┘                         │
                                    ▼
                           ACP prompt into the session (VM)
                                    │
host: delivery <── reply ───────────┘
      release the lease ─> idle timeout ─> VM pauses
```

Host (always runs, small):

| Part | Package (proposed) | Function |
| :--- | :--- | :--- |
| Event queue and runner | `internal/bot` | One queue for each session; starts a turn; holds the lease |
| Scheduler | `internal/bot/schedule` | Timers and cron in the host state database |
| Channels | `internal/bot/channel/<name>` | Receive messages, send replies |
| Webhook entry | `internal/api` | Verifies a secret or a signature, makes an event |
| Bot tools | Host MCP handler and `lbx` | The agent manages schedules, wakes, and messages |

VM (runs only during a turn): the harness, its tools, the memory files.

## 5. Turn lifecycle

1. An event arrives at the host. The host writes it to the queue of its
   session in the state database. A restart of the host does not lose it.
2. The runner takes the next event of the session. One session runs one
   turn at a time; other events wait.
3. The runner calls the VM controller to start or resume the VM, and it
   holds a lease of the new kind `task`
   ([internal/vmm/controller.go](../internal/vmm/controller.go) has `pty`
   and `desktop`).
4. The runner sends the prompt into the session through the ACP bridge
   ([internal/acp](../internal/acp)). A session that does not exist is
   made first.
5. When the turn ends, the runner gives the last message of the agent to
   the delivery of the event (a channel reply, or nothing for a silent
   schedule), and releases the lease.
6. With no lease, the VM pauses after the idle timeout. A turn that an
   event started uses a shorter timeout than `LYDIABOX_IDLE_TIMEOUT`
   (proposed: 2 minutes), because no person is there.

A pause keeps the guest memory, so a resume is fast. An InstaBox wake can
take 45 seconds; a channel shows its typing indicator during this time.

### 5.1 What is work

| State | Does the VM stay on |
| :--- | :--- |
| A turn runs | Yes (`task` lease) |
| A person has a terminal or the desktop open | Yes (`pty`, `desktop` leases, as today) |
| The turn ended, and a process that the agent registered still runs | Yes, until the process ends or its time limit |
| The turn ended, and other processes run | No. The pause stops them; they continue at the next resume |
| The bot waits for a message or a timer | No |

A process is registered with `lbx hold -- <command>`. The guest reports
the start and the end of the process to the host; the host holds a `task`
lease between them. The hold has a time limit (proposed default: 2 hours,
with a host setting for the maximum).

### 5.2 Limits

- A turn has a time limit (proposed default: 30 minutes). At the limit
  the runner cancels the turn through ACP and reports this in the
  delivery.
- A tenant has a limit of concurrent turns (proposed default: 2).
- The queue of a session has a length limit. A full queue rejects the
  event, and a channel sender gets a message.

## 6. Events

### 6.1 Schedules

- A schedule has: an ID, the session, a prompt, a time rule (one time, an
  interval, or a cron expression with a time zone), a delivery, and a
  state (on, off).
- The schedules are rows in the host state database, with the tenant.
- The scheduler keeps one timer for the next due schedule. It does not
  poll the VM.
- Missed runs: when the host was down at the due time, the schedule runs
  one time after the start, not one time for each missed run.
- A "heartbeat" (the agent wakes at an interval and looks for work) is a
  schedule that the user makes. It is not on by default: each run starts
  the VM and uses model tokens. Use an event (a webhook, a new message)
  where one exists.

### 6.2 Wake requests (loops)

A harness loop or a `cron` in the VM stops when the VM pauses. For work
of the form "look again in 20 minutes", the agent calls
`lbx wake --in 20m "<prompt>"` and ends its turn. The host makes a
one-time schedule for the same session. The agent repeats this until the
work is complete.

### 6.3 Channels

A channel adapter is Go code on the host:

```go
type Channel interface {
    Name() string
    // Run receives messages until ctx ends and gives each one to sink.
    Run(ctx context.Context, tenantID string, sink func(Inbound)) error
    Send(ctx context.Context, tenantID string, out Outbound) error
}
```

| Phase | Channel | Transport | Public entry needed |
| :--- | :--- | :--- | :--- |
| First | Telegram | Bot API long polling | No |
| First | Slack | Socket Mode | No |
| Later | Email | To be decided (IMAP polling on the host, or an inbound provider) | To be decided |
| Not planned | WhatsApp, iMessage, Signal | A bridge program that always runs | - |

- **Pairing.** The bot answers only senders that the user approved. An
  unknown sender gets a one-time code; the user enters the code in the
  web UI. Messages of an unknown sender never reach the agent.
- **Session mapping.** Each chat (a direct chat, or one group thread) has
  one session: the "home session" of the chat. The user can start a new
  one with a command in the chat.
- **Text only at first.** Files and images are a later addition; they go
  to a directory in the workspace, and the prompt names the path.
- **Tokens.** The bot token of each channel is encrypted with the master
  key in the state database. It never goes to the VM.

### 6.4 Webhooks

- Route: `POST /api/v1/hooks/<hook id>`. The hook has a secret (a header
  with a token, or an HMAC signature of the body). The body becomes part
  of the prompt, with a size limit.
- With Cloudflare Access, the route needs a bypass rule
  (`lydiabox cloudflare setup -bypass` supports paths). The hook secret
  is then the only protection, so the ID and the secret are random and
  long, and the route has a rate limit.

## 7. Tools for the agent

One host MCP handler, reached in the VM in the same way as the connector
MCP server (`127.0.0.1:8911/mcp`, [api.md](api.md)), and the same
operations in the `lbx` CLI:

| Operation | CLI |
| :--- | :--- |
| Add, list, change, remove a schedule | `lbx schedule add\|list\|set\|remove` |
| Wake this session later | `lbx wake --in <duration> "<prompt>"` |
| Keep the VM on for a process | `lbx hold -- <command>` |
| Send a message to the user outside a reply | `lbx notify "<text>"` |

`lbx notify` sends to the default channel of the user. With no channel,
the message shows in the web UI only.

The managed instruction block gets a second part:

- Timers and loops in the VM stop when the VM pauses. Use `lbx schedule`
  and `lbx wake`.
- How to send a message, and when (work is complete; a decision is
  necessary).
- Where the memory files are (section 8).

## 8. Memory

Memory is files in the agent home, so that each harness can read and
write them with its own file tools:

| File | Content | Limit |
| :--- | :--- | :--- |
| `~/.lydiabox/memory/USER.md` | Who the user is; preferences | Small; fully in the instruction block |
| `~/.lydiabox/memory/MEMORY.md` | An index: one line for each topic file | Small; fully in the instruction block |
| `~/.lydiabox/memory/<topic>.md` | Details of one topic | Read on demand |

- The instruction wirer puts the content of `USER.md` and `MEMORY.md`
  into the managed block before each harness start, so the agent knows
  them without a tool call. The block tells the agent to keep the files
  current.
- The persona (the name and the style of the bot) is one more file,
  `~/.lydiabox/memory/PERSONA.md`, which the user edits in the Files
  page.
- Search of earlier sessions is a later addition: the host already keeps
  a copy of the events of each session in the provider storage mode
  (`session_events_cache`). A tool can search them with SQLite FTS5.

## 9. Safety for work with no person present

The harnesses run in full-access mode, and the VM is the boundary
([design.md §4.4](design.md#44-magpie-integration--multi-harness-sessions-internalmagpie--internalharness)).
Events add text from other people (a chat message, a webhook body, an
email). This text can contain instructions (prompt injection).

- The prompt marks the event content as data from a named source, apart
  from the instructions of the user.
- Pairing (section 6.3) keeps unknown senders away.
- Actions that leave the VM through the host go through tools that the
  host controls: connector tools and `lbx notify`. For a turn that an
  event started, the host can demand an approval for a class of tools
  (for example `slack_post_message` to a channel other than the user's
  own). The approval request goes to the user through the channel; the
  turn waits, with a time limit.
- Open: the list of tool classes that need an approval, and the default
  (section 12).

## 10. Web UI

- Connectors page: a "Channels" group (add a Telegram or Slack bot, pair
  a sender, select the default channel).
- A "Schedules" list: the schedules, their next run, their last result,
  on and off.
- A session that an event started shows the source of each turn.
- No VM controls are added
  (the Desktop page keeps them).

## 11. Phases and gates

| Phase | Content | Gate |
| :--- | :--- | :--- |
| B1 | `task` lease, event queue, runner, `POST /api/v1/tasks`, short idle timeout | A task starts a paused VM, runs one turn in each of the five harnesses (fake agents in tests), and the VM pauses again |
| B2 | Scheduler, `lbx schedule`, `lbx wake`, `lbx hold`, instruction block | A schedule runs while the VM is paused; a missed run happens one time; a held process keeps the VM on and a not-held process does not |
| B3 | Telegram and Slack adapters, pairing, `lbx notify`, Channels UI | A message from a paired sender gets a reply; an unknown sender gets a code only; tokens are not in the VM |
| B4 | Memory files and the instruction wirer | A fact that one harness writes is in the instruction block of another harness at its next start |
| B5 | Webhooks, approvals | A signed webhook starts a turn; a wrong signature gets `401`; an approval stops a tool call until the user answers |

Each phase has tests with `CGO_ENABLED=0 go test -race ./...` and fake
channel servers. Checks against real Telegram and Slack accounts get a
manual checklist, as the connectors have
([connectors-manual-test.md](connectors-manual-test.md)).

## 12. Open decisions

1. The idle timeout after an event turn (proposed: 2 minutes).
2. The limits of section 5.2 and the time limit of `lbx hold`.
3. The tool classes that need an approval in an event turn, and the
   default.
4. Email: IMAP polling on the host, or an inbound mail provider.
5. Group chats: answer each message, or only a mention.
6. Whether a schedule can select a harness and a model that differ from
   its session.
