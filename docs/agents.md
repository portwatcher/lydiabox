# Models, sessions, and agent tools

## Models and sessions

`lydiabox up` runs magpie on `127.0.0.1:3425` (`LYDIABOX_MAGPIE_ADDR`). Add providers and routing
groups in the Models page; it also shows the health of each provider, the
models with the harnesses that used them last, and the token use and cost
that sessions report. A session chooses its model. Upstream
keys stay in `$LYDIABOX_DATA_DIR/state/magpie`. Inside the VM, harnesses
use the gateway at `http://127.0.0.1:3425` with a placeholder token; the
host side of the tunnel replaces it with a revocable gateway key.

Instead of an API key, you can sign in to a Claude subscription (for Claude
Code), a ChatGPT subscription (for Codex), or a Google account with
Antigravity (for Antigravity) in the Subscriptions panel of the Models page. magpie does the sign-in on the host and keeps the tokens in
the same directory; the harnesses in the VM keep the placeholder token. Read
the provider terms first: see
[docs/subscriptions-manual-test.md](subscriptions-manual-test.md).

A hosted cell (`LYDIABOX_CELL_MODE`) uses guest-native mode
(`LYDIABOX_GUEST_NATIVE`, on by default in cell mode): magpie does not run,
and each harness signs in itself inside the VM. On the Models page,
**Sign in** opens a VM terminal that runs the sign-in of that harness
(`claude auth login`, `codex login --device-auth`, `opencode auth login`,
`agy`, or `~/.dsh/.env` for dsh). Tokens and API keys stay in the VM home,
and model traffic goes from the VM to the provider. See
[docs/design.md section 4.4.2](design.md#442-guest-native-mode-hosted-cells).

The Studio lists the sessions of all five harnesses from `/home/agent`,
also while the VM is off. A harness session opens in a chat view: the
guest runs the harness's Agent Client Protocol (ACP) agent and streams its
messages, tool calls with their output, plan, approvals, and token use.
The terminal of the same session is one switch away (the switch resumes
the same native session in the harness TUI). See
[docs/harness-formats.md](harness-formats.md).

## Browser and computer use

Agents in the VM use the desktop like a person, on the screen that you
watch and can take over. Each harness gets the tools in two forms:

- the `lydiabox` MCP server (`http://127.0.0.1:8910/mcp`): `computer_*`
  tools for the X11 desktop and `browser_*` tools for the desktop Chrome;
- the `lbx` command in the shell, with the same operations:

```sh
lbx browser open https://example.com
lbx browser snapshot          # [e1] link "Learn more" -> https://...
lbx browser click e1
lbx browser type e3 "query" --submit
lbx computer screenshot       # prints the path of a PNG
lbx browser help
```

The wirers write a short marked block about these tools into the global
instruction file of each harness (`~/.claude/CLAUDE.md`,
`~/.codex/AGENTS.md`, `~/.config/opencode/AGENTS.md`, `~/.dsh/AGENTS.md`,
`~/.gemini/GEMINI.md`), so agents know them without a prompt. Your own text
in these files stays. While you have taken over the desktop, agent actions
wait up to 30 s and then report the takeover.

## Agent skills and CLI-Anything

Every harness also gets two LydiaBox skills (`SKILL.md`), written into its
global skill directory before each start:

- `lydiabox-cli-hub`: find and install agent-native CLIs for desktop
  applications with `cli-hub` from
  [CLI-Anything](https://github.com/HKUDS/CLI-Anything). The full guest
  image has `cli-hub` and `uv` in `/opt/cli-hub`; no hub CLI is
  preinstalled. Installs go to `~/.local` and persist. cli-hub sends no
  usage events (`CLI_HUB_NO_ANALYTICS=1`).
- `lydiabox-install-software`: which install methods persist on each VM
  type, and how to start GUI programs on the desktop.

Skill directories: `~/.claude/skills` (Claude Code), `~/.agents/skills`
(Codex, OpenCode, dsh), `~/.gemini/config/skills` (Antigravity).
LydiaBox writes only `lydiabox-*` directories; your own skills stay. See
[docs/design.md](design.md) section 4.4.3.

## Connectors

Connect GitHub, Google Drive, Notion, or Slack in the Connectors page:

- paste a personal access token or integration token; or
- configure an OAuth app (Authorization Code with PKCE): set
  `LYDIABOX_<PROVIDER>_CLIENT_ID` and `_CLIENT_SECRET`, or save the client
  in the page, and register the callback URL
  `http(s)://<host>/api/v1/connectors/<provider>/callback`.

```sh
curl -H "Authorization: Bearer $TOKEN" -d '{"token":"ghp_..."}' \
  http://localhost:8080/api/v1/connectors/github/token
```

To test the connectors against the real providers, use [docs/connectors-manual-test.md](connectors-manual-test.md).

Tokens are AES-256-GCM encrypted in the host database and refresh
automatically. In the VM, `git` gets a fresh GitHub token from
`lydiabox-guest git-cred` for each push or pull, and the harnesses use the
connector MCP server at `http://127.0.0.1:8911/mcp`. The same server is on
the host at `http://<host>:8080/mcp/connectors` (admin token as a Bearer
token). Every token issue and tool call is in the audit log.
