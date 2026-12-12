# Remote access and the desktop stream

## Remote access with Cloudflare Zero Trust

One command connects LydiaBox to a hostname on your Cloudflare account.
Only the emails you give can sign in (Cloudflare sends a one-time PIN), and
the host needs no open port. Create an API token with the permissions in
[docs/remote-access-manual-test.md](remote-access-manual-test.md#1-before-you-start),
enable Zero Trust once in the Cloudflare dashboard (pick a team name), then:

```sh
export LYDIABOX_CLOUDFLARE_API_TOKEN=... LYDIABOX_CLOUDFLARE_ACCOUNT_ID=...
lydiabox cloudflare setup -hostname agent.example.com -email me@example.com
lydiabox up                    # runs cloudflared; open https://agent.example.com
```

`setup` creates (or reuses) a Cloudflare Tunnel, a proxied DNS record, an
Access application with a policy for the emails, a service token, and a
Cloudflare Realtime TURN key for the desktop stream (`-turn=false` skips
it). It stores the tokens encrypted in the state database. Run it again to
change the emails; `lydiabox cloudflare status` shows the setup and
`lydiabox cloudflare teardown` deletes it. `lydiabox up` downloads the
pinned `cloudflared` on first use. The Connectors page shows the remote access
state, or these steps with copy buttons while it is off.

- With a tunnel, `lydiabox up` listens on `127.0.0.1:8080`, so that every
  request goes through Cloudflare Access. To also serve the LAN, set
  `LYDIABOX_LISTEN_ADDR=0.0.0.0:8080`; there, only the admin token
  protects LydiaBox.
- The web UI skips the token prompt for an Access login and shows the
  email. The admin token keeps working everywhere.
- The desktop stream relays through the stored TURN key (relay only, no
  UDP port), so video works through the tunnel with no extra setting.
  Cloudflare bills TURN traffic above its free monthly amount. Any
  `LYDIABOX_STUN_*` or `LYDIABOX_*TURN*` setting replaces the stored key.
- Scripts, WebDAV, and S3 clients send the service token headers that
  `setup` prints, in addition to the admin token:

  ```sh
  curl -H "CF-Access-Client-Id: $CF_ID" -H "CF-Access-Client-Secret: $CF_SECRET" \
    -H "Authorization: Bearer $LYDIABOX_AUTH_TOKEN" https://agent.example.com/api/v1/status
  rclone lsd :webdav: --webdav-url=https://agent.example.com/webdav/ --webdav-user=lydiabox \
    --webdav-pass="$(rclone obscure "$LYDIABOX_AUTH_TOKEN")" \
    --header "CF-Access-Client-Id: $CF_ID" --header "CF-Access-Client-Secret: $CF_SECRET"
  ```

- Clients that cannot send extra headers (macOS Finder, the AWS CLI) need
  `setup -bypass /webdav,/s3`. These paths then skip the Access login, and
  only the admin token protects them.
- To run cloudflared yourself, or to use an Access application that you made
  by hand, set `LYDIABOX_CLOUDFLARE_TUNNEL=off` and the
  `LYDIABOX_ACCESS_*` variables (see [.env.example](../.env.example)).

## Desktop stream through a TURN relay

The desktop stream is WebRTC media on UDP. When browsers cannot reach
`LYDIABOX_WEBRTC_UDP_PORT` (a Cloudflare Tunnel, a host with no inbound
port), configure a TURN server. The host sends the same STUN and TURN
servers to the browser and to the guest peer, so the stream can go through
the relay from both sides. `lydiabox cloudflare setup` (the section above) does this for you: it creates a Cloudflare Realtime TURN key, and `lydiabox up`
then relays the stream through it with no UDP port. To use another TURN
server or a key that you made yourself, set the variables below; any STUN or
TURN setting replaces the stored key. For a tunnel-only host:

```sh
LYDIABOX_CLOUDFLARE_TURN_KEY_ID=...        # or LYDIABOX_TURN_URLS with credentials
LYDIABOX_CLOUDFLARE_TURN_API_TOKEN=...
LYDIABOX_WEBRTC_RELAY_ONLY=true
LYDIABOX_WEBRTC_UDP_PORT=0
```

`turn:...?transport=tcp` and `turns:` URLs work on networks that block UDP.
The guest sends RTP packets of at most 1100 bytes and a keyframe every 2
seconds, so that a relayed stream needs no IP fragments and a new viewer
gets a picture soon. The guest log has one line when a viewer joins, when
`ffmpeg` starts or stops, and every 30 seconds with the packets, bytes, and
keyframes that it sent (`level=WARN` when it sent nothing).
Minted credentials (Cloudflare, `LYDIABOX_TURN_SECRET`) are renewed before
`LYDIABOX_TURN_TTL` ends. With `chv`, the guest cannot reach private
networks or the host, so the TURN server needs a public address. The
guest also gets the TURN credentials: a self-run TURN server must refuse
relays to private, loopback, and link-local addresses (coturn
`denied-peer-ip`), and static credentials (`LYDIABOX_TURN_USERNAME`) stay
valid for the guest after the viewer closes.
[docs/turn-manual-test.md](turn-manual-test.md) is the check with a
real TURN service.
