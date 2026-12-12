# Setup wizard: design

Status: proposal. No part of this document is implemented. It applies to
the self-hosted core in this repository. A hosted service
([cloud-design.md](cloud-design.md)) does not use the wizard.

Goal: a person with one Linux server gets a working personal agent, with
a login by their own email, from one command on their laptop.

## 1. Present system

The quick start of the [README](../README.md#quick-start) needs these
manual steps:

- Build the binaries and the guest image from source. There is no
  release of the binaries or the images.
- A Linux host with FUSE, Docker or KVM, and an S3 bucket; a `.env` file
  written by hand.
- A second command, `lydiabox cloudflare setup`, with an API token and an
  account ID that the user finds in the Cloudflare dashboard.
- For an InstaBox machine: build the image, push it to a registry, import
  a snapshot, and supply a TURN key ([instabox.md](instabox.md)).

The `chv` driver needs the JuiceFS storage mode, and that mode needs the
S3 settings
([internal/config/validate.go](../internal/config/validate.go)).

## 2. Decisions

| Topic | Decision |
| :--- | :--- |
| Where LydiaBox runs | A Linux server that the user reaches with SSH (default), or the machine of the wizard when it is Linux |
| Server systems | Linux only (amd64 and arm64). macOS and Windows servers are not supported; the wizard itself runs on macOS, Linux, and Windows |
| What SSH does | It installs LydiaBox on the server. The control plane and the VM both run on the server. There is no SSH VM driver |
| Agent VM | On the same server (default: `chv` with KVM, else `docker`), or an InstaBox machine with the user's own API key (not the default) |
| Remote access | Cloudflare Access, configured in the wizard in one flow |
| Split of work | The CLI does what needs root and SSH. The web UI does what needs a browser (model sign-in, connectors, channels) |

Why the control plane is on the server: it must always run, because it
holds the timers and the channel connections of the bot
([personal-bot-design.md](personal-bot-design.md)). A laptop sleeps.

Why SSH and no stored key: the wizard calls the `ssh` program of the
system. The user's `~/.ssh/config`, agent, `known_hosts`, jump hosts, and
Tailscale SSH work as usual. LydiaBox stores no SSH key.

## 3. Flow of `lydiabox setup`

```
lydiabox setup                # questions in the terminal
lydiabox setup --host me@server --yes ...   # for scripts
```

1. **Target.** Ask for the SSH destination (or "this machine"). Run one
   command to test the connection and `sudo`.
2. **Checks on the server.** Report each result; stop with a clear
   message when a hard requirement fails.

   | Check | Hard requirement |
   | :--- | :--- |
   | Linux, amd64 or arm64, systemd | Yes |
   | CPU, memory, free disk space (the desktop image is some GB) | Minimum values, to be measured |
   | `/dev/kvm` | No; selects `chv` or `docker` |
   | `/dev/fuse` | Only for the JuiceFS mode |
   | Docker | Only for the `docker` driver; the wizard installs it after the user agrees |
   | Outbound HTTPS to the release, the image registry, and Cloudflare | Yes |

3. **Agent VM.** Default: this server. Option: InstaBox (section 6).
4. **Backup storage.** One question: "Do you have an S3 or R2 bucket for
   backups (recommended)?" The wizard selects the modes; the user does
   not see their names.

   | KVM | Bucket | Driver | Storage mode |
   | :--- | :--- | :--- | :--- |
   | Yes | Yes | `chv` | `juicefs` |
   | Yes | No | `docker` now; `chv` after the core change of section 7 | `provider` |
   | No | Yes or no | `docker` | `provider` (the bucket gets the state database backup) |

   With no bucket, the wizard says that the agent files are on the server
   disk only.
5. **Install.** Copy the binary for the server architecture to
   `/usr/local/bin`, write `/etc/lydiabox/lydiabox.yaml` (mode `0600`) and
   a systemd unit, get the guest image, start the service, and wait for
   `GET /api/v1/status`.
6. **Master key.** Copy `state/master.key` to the laptop and tell the
   user to keep it. It decrypts the stored tokens after a recovery.
7. **Remote access.** Section 4. With no Cloudflare account or no domain,
   the wizard prints the reason and uses the fallback of section 5.
8. **End.** Print the URL. The web UI shows a first-run list: sign in to
   a model, add a connector, add a channel.

A second run of `lydiabox setup` on a server that has LydiaBox is an
upgrade: it replaces the binary and the images, keeps the data directory
and the master key, and starts the service again. `lydiabox setup
--remove` stops the service and removes the unit and the binary; it keeps
the data unless the user confirms the deletion.

## 4. Cloudflare Access in the wizard

`lydiabox cloudflare setup` already makes the tunnel, the DNS record, the
Access application and policy, a service token, and a TURN key
([remote-access.md](remote-access.md#remote-access-with-cloudflare-zero-trust)). The
wizard adds the steps before it.

1. **Find credentials on the laptop**, in this order: the variable
   `LYDIABOX_CLOUDFLARE_API_TOKEN`; a `wrangler` login; a `cloudflared`
   certificate (`~/.cloudflared/cert.pem`).
2. **Test the permissions** of what was found. Expected (to be verified
   against the real service): the `cloudflared` certificate manages
   tunnels and DNS of one zone and cannot make an Access application;
   the `wrangler` login has no Access and no TURN permission. So a found
   credential is used to read the account and zone lists, and the next
   step is usually necessary.
3. **Ask for an API token.** Open the token page of the Cloudflare
   dashboard (with the permissions filled in, if a template link is
   possible), and show the permission list of
   [remote-access-manual-test.md](remote-access-manual-test.md#1-before-you-start).
   Read the token with no echo. Test each permission and name a missing
   one.
4. **Select** the account, the zone, the host name (default
   `agent.<zone>`), and the emails that can sign in. The wizard finds the
   account ID.
5. **Zero Trust.** When the account has no Zero Trust team name, print
   the dashboard link and wait. Cloudflare needs this step in the
   browser.
6. **Apply** on the server with the existing setup code.
7. **Verify** from the laptop: a request with no login gets a redirect to
   the Access login of the team.

Rules:

- The API token is used during the setup only. The server keeps the
  tunnel token, the service token, and the TURN key (encrypted, as
  today), not the API token. `teardown` and a change of the emails ask
  for a token again.
- The token goes to the server through the SSH connection on standard
  input, not as a command argument and not in a file.
- The TURN key of the setup makes the desktop stream work through the
  tunnel with no UDP port.
- The webhook route of the bot needs a bypass path
  ([personal-bot-design.md §6.4](personal-bot-design.md#64-webhooks)).
  The wizard adds it only when the user turns on webhooks.

## 5. Fallback with no Cloudflare

Requirement of section 4: a Cloudflare account and a domain on it. When
the user has none:

- LydiaBox listens on `127.0.0.1:8080` of the server.
- `lydiabox open` on the laptop starts an SSH port forward and opens the
  browser with the admin token.
- The desktop stream needs UDP from the browser to the server, or a TURN
  relay. An SSH forward carries TCP only. The wizard tests this and
  tells the user when the desktop stream cannot work.
- The wizard can run the Cloudflare part later:
  `lydiabox setup --access`.

## 6. InstaBox option

For a server that is too small for the desktop image, or has no KVM: the
control plane runs on the server, and the VM is an InstaBox machine of
the user's own account.

- The wizard asks for the API key (no echo) and stores it in a `0600`
  file on the server.
- The wizard imports the public guest image as a snapshot
  ([internal/instabox/importer.go](../internal/instabox/importer.go)), so
  that the user does not build or push an image.
- A machine gets no inbound UDP, so this option needs the TURN key of
  section 4.
- This option uses no private content of a hosted service.

## 7. Work that the wizard needs first

1. **Releases.** A release workflow that publishes:
   - `lydiabox` for darwin, linux, and windows (amd64 and arm64) and
     `lydiabox-guest` for linux, with checksums;
   - the guest image (Ubuntu, both architectures) in a public registry;
   - the `chv` images (`vmlinux`, `initramfs.cpio.gz`, `rootfs.squashfs`)
     at a URL for `LYDIABOX_ROOTFS_URL`;
   - the InstaBox image (Debian, amd64) in a public registry.
   The wizard installs the version of its own binary and verifies the
   checksums.
2. **Importer check.** Confirm that the InstaBox importer accepts a
   public image with no registry login.
3. **Optional core change: `chv` with no bucket.** JuiceFS can keep its
   objects in a local directory. With this, a KVM server with no bucket
   gets the VM boundary of `chv`. Until then such a server uses `docker`.

## 8. Security notes

- The wizard asks before each step that needs root (install Docker,
  write the systemd unit).
- The `docker` driver shares the kernel of the server, and the harnesses
  run in full-access mode with `sudo` in the container. The wizard says
  this and recommends a server with KVM or a server for this use only.
- The service listens on `127.0.0.1` when the tunnel is on, so that each
  request goes through Cloudflare Access.
- The wizard writes no secret to the terminal history, to a command
  line, or to its log.

## 9. Phases and gates

| Phase | Content | Gate |
| :--- | :--- | :--- |
| W0 | Release workflow and public images | A clean Linux machine runs a released binary with released images, with no source build |
| W1 | `lydiabox setup` over SSH: checks, install, systemd, master key copy, `lydiabox open` | On a new amd64 and a new arm64 server, one command gives a working terminal session; a second run is an upgrade that keeps the data |
| W2 | Cloudflare flow of section 4 | With one pasted token, the URL shows the Access login, an allowed email signs in, and the desktop stream plays; a token with a missing permission gets a message that names it |
| W3 | InstaBox option | With one pasted API key, the wizard imports the image and a terminal session works on the machine |
| W4 | First-run list in the web UI | A new install shows the three steps, and each step opens the right page |

Tests use a fake SSH target (a container), the fake Cloudflare API
(`internal/cloudflare/cloudflaretest`), and the fake InstaBox API
(`internal/instabox/instaboxtest`). Real accounts get a manual checklist.

## 10. Open decisions

1. The minimum CPU, memory, and disk values of the checks.
2. Supported distributions for the first version (proposed: current
   Debian and Ubuntu releases).
3. The registry for the public images.
4. Whether `lydiabox setup` on a Linux machine with no SSH target is in
   W1 or later.
5. Whether the wizard offers the core change of section 7 item 3 before
   the first release.
