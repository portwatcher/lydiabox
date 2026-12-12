# Configuration

Set environment variables, or put the same settings in `lydiabox.yaml`.
[.env.example](../.env.example) documents every variable with its YAML key.

| Variable | Default | Description |
| :--- | :--- | :--- |
| `LYDIABOX_STORAGE_MODE` | `juicefs` | `juicefs` (S3-backed host volume) or `provider` (machine disk; see [storage.md](storage.md#provider-storage-mode)) |
| `LYDIABOX_S3_ENDPOINT` | required (`juicefs`) | S3, R2, or MinIO endpoint URL |
| `LYDIABOX_S3_BUCKET` | required (`juicefs`) | Bucket name |
| `LYDIABOX_S3_ACCESS_KEY` | required (`juicefs`) | Access key ID |
| `LYDIABOX_S3_SECRET_KEY` | required (`juicefs`) | Secret access key |
| `LYDIABOX_S3_REGION` | `auto` | Region (AWS needs the bucket region) |
| `LYDIABOX_S3_BUCKET_URL` | derived | JuiceFS `--bucket` URL override |
| `LYDIABOX_LISTEN_ADDR` | `0.0.0.0:8080` (`127.0.0.1:8080` with a tunnel) | Web UI, API, WebSocket, `/webdav`, and the S3 gateway (`/s3`); `unix:/path` listens on a UNIX socket (mode 0660) |
| `LYDIABOX_S3_GATEWAY_ADDR` | `127.0.0.1:8090` | Backend of the S3 gateway (empty or `off` disables it) |
| `LYDIABOX_AUTH_TOKEN` | generated | Admin password (16 characters or more); `LYDIABOX_AUTH_TOKEN_FILE` reads it from a file |
| `LYDIABOX_MASTER_KEY` | generated | 64 hex characters; encrypts connector tokens; `LYDIABOX_MASTER_KEY_FILE` reads it from a file |
| `LYDIABOX_DATA_DIR` | `~/.lydiabox` | Runtime, caches, metadata, and the mount |
| `LYDIABOX_CONFIG` | `./lydiabox.yaml` | YAML configuration file |
| `LYDIABOX_LOG_LEVEL` | `info` | `debug`, `info`, `warn`, or `error` |
| `LYDIABOX_META_SYNC_INTERVAL` | `60s` | Metadata backup interval (minimum 5s) |
| `LYDIABOX_VM_DRIVER` | `auto` | `chv` when `/dev/kvm` is accessible, else `docker`; in the provider storage mode `instabox` when InstaBox settings are set, else `docker` |
| `LYDIABOX_VM_CPUS` | `4` | Guest vCPUs |
| `LYDIABOX_VM_MEM_MB` | `8192` | Guest RAM in MiB |
| `LYDIABOX_GPU_PCI_ADDR` | empty | VFIO PCI address for GPU passthrough (`chv`) |
| `LYDIABOX_IDLE_TIMEOUT` | `20m` | Pause the VM after this long without sessions or viewers (`0` disables) |
| `LYDIABOX_WEBRTC_UDP_PORT` | `50000` | UDP port of the desktop stream (`0` disables forwarding) |
| `LYDIABOX_TENANT_ID` | `default` | Tenant of this process (cell mode) |
| `LYDIABOX_CELL_MODE` | `false` | A cell of a control plane: the tenant ID, admin token, and master key must come from it; no tunnel, no UDP forward |
| `LYDIABOX_INSTABOX_API_KEY`, `_API_KEY_FILE` | empty | InstaBox API key (`ibk_...`) of the `instabox` driver (environment only) |
| `LYDIABOX_INSTABOX_SNAPSHOT` | empty | Snapshot ID (or name) of the imported guest image |
| `LYDIABOX_INSTABOX_API_URL` | `https://api.instabox.sh` | InstaBox API (or a key broker); `https` only, except a loopback test server |
| `LYDIABOX_INSTABOX_IDLE_PAUSE` | `30m` | Idle pause of the machine when no cell holds it awake (5m to 30m, `0` off) |
| `LYDIABOX_MAGPIE_ADDR`, `_WEB_ADDR` | `127.0.0.1:3425`, `127.0.0.1:3426` | Host magpie gateway and its admin web API |
| `LYDIABOX_VM_SUBNET_INDEX` | `auto` | Guest subnet `172.30.<n>.0/24` (`chv`); `auto` reads it from the state database |
| `LYDIABOX_VM_TAP`, `LYDIABOX_VM_NFT_TABLE` | from the tenant ID | TAP device and nftables table (`chv`) |
| `LYDIABOX_STUN_URLS` | Google STUN | STUN URLs of the desktop stream (`none` disables) |
| `LYDIABOX_TURN_URLS` | empty | TURN URLs (`turn:`, `turn:...?transport=tcp`, `turns:`) |
| `LYDIABOX_TURN_USERNAME`, `_PASSWORD` | empty | Static TURN credentials |
| `LYDIABOX_TURN_SECRET` | empty | TURN REST shared secret (coturn); mints short-lived credentials |
| `LYDIABOX_CLOUDFLARE_TURN_KEY_ID`, `_API_TOKEN` | empty | Cloudflare Realtime TURN key; mints credentials for each viewer |
| `LYDIABOX_TURN_TTL` | `1h` | Lifetime of minted TURN credentials (1m to 48h) |
| `LYDIABOX_WEBRTC_RELAY_ONLY` | `false` | Desktop stream through TURN only |
| `LYDIABOX_CLOUDFLARE_API_TOKEN`, `_ACCOUNT_ID` | empty | Cloudflare API access of `lydiabox cloudflare` (environment only) |
| `LYDIABOX_CLOUDFLARE_TUNNEL` | `auto` | `auto` runs cloudflared when a tunnel is set up; `off` never runs it |
| `LYDIABOX_ACCESS_TEAM_DOMAIN`, `_AUD`, `_EMAILS` | stored by setup | Cloudflare Access settings; replace the stored values |
| `LYDIABOX_DOCKER_IMAGE` | `lydiabox/guest:latest` | Guest image of the `docker` driver |
| `LYDIABOX_GUEST_BINARY` | found next to `lydiabox` | Linux `lydiabox-guest` injected into the VM |
| `LYDIABOX_ROOTFS_URL` | empty | Base URL of prebuilt guest images (`chv`) |
| `LYDIABOX_GUEST_NATIVE` | `true` in cell mode, else `false` | Harnesses sign in inside the VM; no host gateway (design section 4.4.2) |
| `LYDIABOX_GATEWAY_UPSTREAM` | `http://` + `LYDIABOX_MAGPIE_ADDR` | LLM gateway that guest traffic goes to |
| `LYDIABOX_OAUTH_RELAY_URL` | empty | Optional OAuth relay for connectors |
| `LYDIABOX_<PROVIDER>_CLIENT_ID`, `_CLIENT_SECRET` | empty | OAuth apps: `GITHUB`, `GDRIVE`, `NOTION`, `SLACK` |
| `LYDIABOX_MIRROR_<BINARY>`, `_SHA256` | pinned | Download mirror for a runtime binary |
