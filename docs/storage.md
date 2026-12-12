# Storage and files

The default storage mode (`juicefs`) keeps `/workspace` and `/home/agent`
on a JuiceFS volume in your S3 bucket. This document describes the other
mode, the recovery, and the file interfaces.

## Provider storage mode

With `LYDIABOX_STORAGE_MODE=provider`, `/home/agent` and `/workspace` stay
on the disk of the agent machine (for example the persistent `/data` disk
of a hosted machine) instead of a JuiceFS volume. LydiaBox then:

- does not need the S3 settings, FUSE, or `juicefs`, and does not install
  or start it;
- reaches the files through the guest daemon: the Files page, the File API,
  the harness config wirers, and the Google Drive tools wake the machine
  when it is paused or stopped (`503` after 90 s without an answer);
- shows the Studio session list from the last scan while the machine is
  paused or stopped, and marks it as cached;
- keeps a copy of the last known events of each session in the host state
  database (prompts, replies, tool input and output; no credentials), so
  that an opened session shows its conversation at once while the machine
  starts or resumes;
- answers `/webdav` and `/s3` with `501`;
- backs up the host state database to S3 only when the S3 settings are
  present (it logs one warning at start when they are absent).

The `docker` driver keeps the trees in the named volumes
`lydiabox-<tenant>-home` and `lydiabox-<tenant>-workspace`; the `instabox`
driver keeps them on the `/data` disk of the machine. The `chv` driver
needs the `juicefs` mode (`auto` selects `instabox` when InstaBox settings
are set, else `docker`). In the guest,
`LYDIABOX_GUEST_HOME_ROOT` and `LYDIABOX_GUEST_WORKSPACE_ROOT` set the root
directories (default `/home/agent` and `/workspace`); file operations run
as the agent user (`LYDIABOX_GUEST_FS_USER`, default `agent`) when the
guest daemon runs as root.

## Backup and recovery

Back up `$LYDIABOX_DATA_DIR/state/master.key`. It decrypts the stored
connector tokens. To recover on a new host, copy the master key to
`$LYDIABOX_DATA_DIR/state/master.key` and start `lydiabox up` with the
same S3 settings and an otherwise empty data directory. LydiaBox restores
the filesystem metadata (`jfs-meta.json.gz`) and the host state database
(connectors, session metadata, model bindings, from
`.lydiabox-system/tenants/default/lydiabox.db.gz`) before it opens them,
and logs each restore. The master key must be the same: with a new key the
state database is restored, but the stored connector tokens cannot be
decrypted (the log tells you), and you must reconnect the connectors. An
existing `lydiabox.db` is never replaced.

## Files, WebDAV, and S3

In the `juicefs` storage mode, files are available while the VM is off: in
the Files page, through the REST API (`/api/v1/fs`), over S3 (below), and
over WebDAV at `http://<host>:8080/webdav/` (user `lydiabox`, password =
admin token). In the `provider` mode only the Files page and the REST API
are available, and they wake the machine. `/webdav/workspace/` and
`/webdav/home/agent/` are the two user trees.

```sh
# macOS Finder: Go > Connect to Server > http://<host>:8080/webdav/
rclone mount :webdav: ~/lydiabox --webdav-url=http://<host>:8080/webdav/ \
  --webdav-user=lydiabox --webdav-pass="$(rclone obscure "$LYDIABOX_AUTH_TOKEN")"
```

The virtual S3 gateway serves the same files on the main port. Use the
endpoint `http://<host>:8080/s3`, the bucket `lydiabox`, and path-style
addressing. The access key is `lydiabox` and the secret key is the admin
token. Object keys are `workspace/...` and `home/agent/...`.

```sh
export AWS_ACCESS_KEY_ID=lydiabox AWS_SECRET_ACCESS_KEY="$LYDIABOX_AUTH_TOKEN"
aws --endpoint-url http://<host>:8080/s3 s3 ls
aws --endpoint-url http://<host>:8080/s3 s3 ls s3://lydiabox/workspace/
aws --endpoint-url http://<host>:8080/s3 s3 cp report.pdf s3://lydiabox/workspace/
rclone lsd :s3:lydiabox/workspace --s3-provider=Minio --s3-force-path-style \
  --s3-endpoint=http://<host>:8080/s3 \
  --s3-access-key-id=lydiabox --s3-secret-access-key="$LYDIABOX_AUTH_TOKEN"
```

In an rclone configuration file, set `endpoint = http://<host>:8080/s3` and
`force_path_style = true`. The gateway process (`juicefs gateway`) listens
on `LYDIABOX_S3_GATEWAY_ADDR` (default `127.0.0.1:8090`). LydiaBox verifies
the SigV4 signature of each request at `/s3`, removes the prefix, and signs
the request again for the gateway.

Put LydiaBox behind TLS before you expose it to a network you do not
trust. The simplest way is Cloudflare Zero Trust
([remote-access.md](remote-access.md)).
