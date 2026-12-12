# LydiaBox

LydiaBox (`lydiabox`) is a self-hostable personal agent workstation. One
static Go binary runs the control plane on your server:

- an S3-backed POSIX filesystem (JuiceFS) for `/workspace` and
  `/home/agent`, readable and writable while the agent VM is off;
- an agent VM (Cloud Hypervisor on Linux with KVM, or a Docker container)
  with an Xfce desktop, Chrome, Blender, and five agent harnesses
  (`claude-code`, `codex`, `dsh`, `antigravity`, `opencode`);
- the magpie LLM gateway, which keeps upstream API keys on the host;
- GitHub, Google Drive, Notion, and Slack connectors whose tokens never
  reach the VM disk;
- a web workstation: agent sessions in a chat view or a terminal, live
  desktop with takeover, files, models, and connectors.

## Quick start

You need a Linux host with FUSE (`/dev/fuse`), Docker or KVM, and an S3,
Cloudflare R2, or MinIO bucket.

```sh
make build                       # dist/lydiabox and dist/lydiabox-guest
cp .env.example .env             # fill the LYDIABOX_S3_* values
set -a; . ./.env; set +a
./dist/lydiabox up
```

`lydiabox up` does everything on first start:

1. It downloads `juicefs` and `magpie` (and `cloud-hypervisor` and
   `virtiofsd` for the `chv` driver) into `$LYDIABOX_DATA_DIR/runtime/bin`
   and verifies their pinned SHA256 checksums.
2. It restores the filesystem from the metadata backup in the bucket, or
   formats a new JuiceFS volume, and mounts it.
3. It prints a generated admin token (saved in
   `$LYDIABOX_DATA_DIR/state/auth.token`) unless you set
   `LYDIABOX_AUTH_TOKEN`.

Open `http://<host>:8080/` and sign in with the admin token. The VM starts
when you open a terminal session or the desktop, and pauses after
`LYDIABOX_IDLE_TIMEOUT` without activity.

```sh
./dist/lydiabox status           # VM, mount, and S3 sync state
./dist/lydiabox runtime status   # runtime binaries and guest images
./dist/lydiabox version
```

Back up `$LYDIABOX_DATA_DIR/state/master.key`: it decrypts the stored
connector tokens after a recovery
([docs/storage.md](docs/storage.md#backup-and-recovery)).

Put LydiaBox behind TLS before you expose it to a network that you do not
trust. One command gives it a hostname with an email login through
Cloudflare Zero Trust:

```sh
export LYDIABOX_CLOUDFLARE_API_TOKEN=... LYDIABOX_CLOUDFLARE_ACCOUNT_ID=...
lydiabox cloudflare setup -hostname agent.example.com -email me@example.com
```

See [docs/remote-access.md](docs/remote-access.md) for the token
permissions and the options.

## Documentation

| Document | Content |
| :--- | :--- |
| [docs/configuration.md](docs/configuration.md) | Every setting; [.env.example](.env.example) has the YAML keys |
| [docs/vm-drivers.md](docs/vm-drivers.md) | `chv`, `docker`, and `instabox` drivers, hosts without KVM or FUSE, GPU passthrough, cell mode |
| [docs/storage.md](docs/storage.md) | Storage modes, backup and recovery, Files, WebDAV, and S3 |
| [docs/remote-access.md](docs/remote-access.md) | Cloudflare Zero Trust and the TURN relay of the desktop stream |
| [docs/agents.md](docs/agents.md) | Models and subscriptions, sessions, browser and computer use, skills, connectors |
| [docs/api.md](docs/api.md) | HTTP and WebSocket API |

Design and status:

| Document | Content |
| :--- | :--- |
| [docs/design.md](docs/design.md) | Architecture |
| [docs/status.md](docs/status.md), [docs/conformance.md](docs/conformance.md) | Implementation status and test runs |
| [docs/cloud-design.md](docs/cloud-design.md) | Design of a hosted service on this core ([InstaBox](docs/cloud-instabox.md), [own compute](docs/cloud-own-compute.md)); [docs/instabox.md](docs/instabox.md) describes the InstaBox client and image |
| [docs/personal-bot-design.md](docs/personal-bot-design.md) | Proposal: schedules, chat channels, and memory, with a VM that sleeps when there is no work |
| [docs/setup-wizard-design.md](docs/setup-wizard-design.md) | Proposal: one command that installs LydiaBox on a Linux server with Cloudflare Access |

## Development

```sh
make build          # web UI (when npm exists), dist/lydiabox, dist/lydiabox-guest
make test           # CGO_ENABLED=0 tests, then the race detector
make lint           # go vet, gofmt, staticcheck, shellcheck
```

[CONTRIBUTING.md](CONTRIBUTING.md) has the other targets, the test gates,
and the repository layout.

## License

LydiaBox is licensed under the [Apache License 2.0](LICENSE). See
[NOTICE](NOTICE) for third-party material in this repository. The runtime
binaries that `lydiabox up` downloads have their own licenses.

To report a vulnerability, see [SECURITY.md](SECURITY.md). To contribute,
see [CONTRIBUTING.md](CONTRIBUTING.md).
