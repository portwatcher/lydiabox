# Agent VM drivers

`LYDIABOX_VM_DRIVER` selects the driver ([configuration.md](configuration.md)).

## Cloud Hypervisor (`chv`, Linux with KVM)

Requirements:

- `/dev/kvm` readable and writable by the user that runs `lydiabox`;
- root (or `CAP_NET_ADMIN`) for the TAP device and NAT rules;
- `nft` (or `iptables` and `ip6tables`), `ip`, and `sysctl` for networking;
- `mkfs.ext4` (e2fsprogs) for the persistent root image and the guest
  binary image;
- guest images: `vmlinux`, `initramfs.cpio.gz`, and `rootfs.squashfs` in
  `$LYDIABOX_DATA_DIR/runtime/images`.

Build the guest images locally with Docker (BuildKit), or download them
from a server that publishes the same files with a `SHA256SUMS` list:

```sh
./dist/lydiabox runtime build-rootfs        # or: make rootfs
LYDIABOX_ROOTFS_URL=https://example.com/lydiabox/images ./dist/lydiabox runtime fetch-images
```

`lydiabox up` downloads `cloud-hypervisor` and, on amd64, `virtiofsd`.
Upstream has no arm64 `virtiofsd`, so on arm64 `runtime build-rootfs` also
builds it from source with Docker (static, about one minute) and installs
it. To build it alone: `make virtiofsd`, then
`./dist/lydiabox runtime install-local virtiofsd dist/virtiofsd-linux-arm64`. The guest
boots `rootfs.squashfs` read-only with a persistent overlay
(`system/root-upper.img` on JuiceFS), so `apt install`, `/etc` changes,
and browser profiles survive a restart. `/home/agent` and `/workspace` are
shared through virtio-fs. The guest has the address `172.30.0.2/24`
behind NAT and cannot reach private networks of the host. Other tenants
get their own subnet, `172.30.<n>.0/24` (n = 1 to 254, kept in the state
database).

## Several processes on one host (cell mode)

One `lydiabox up` process serves one tenant. To run several on one host
(one "cell" for each tenant), give each process its own
`LYDIABOX_TENANT_ID`, `LYDIABOX_DATA_DIR`, and host addresses:
`LYDIABOX_LISTEN_ADDR`, `LYDIABOX_S3_GATEWAY_ADDR`, `LYDIABOX_MAGPIE_ADDR`,
`LYDIABOX_MAGPIE_WEB_ADDR`, and `LYDIABOX_WEBRTC_UDP_PORT` (or `0`).
`LYDIABOX_CELL_MODE=true` marks a cell of a control plane: it refuses to
start without `LYDIABOX_TENANT_ID`, the admin token, and the master key
(the `_FILE` forms keep them out of the environment), never generates or
prints a secret, never runs cloudflared, and forwards no UDP port by
default. `GET /api/v1/ready` answers with the tenant ID when the cell
serves; `LYDIABOX_LISTEN_ADDR=unix:/run/lbx/<tenant>.sock` keeps the cell
off the network. With
`chv`, also set `LYDIABOX_VM_SUBNET_INDEX`: each process has its own state
database, so `auto` gives every non-default tenant index 1. The TAP name
and the nftables table come from the tenant ID; `LYDIABOX_VM_TAP` and
`LYDIABOX_VM_NFT_TABLE` override them.

## Remote guest link

A remote VM driver reaches a guest that has no vsock and no shared socket
(a hosted machine behind an HTTPS proxy) through one WebSocket that the
host dials. Start the guest daemon with
`lydiabox-guest serve -listen ws://0.0.0.0:<port>[/path]` and the link
secret in `LYDIABOX_LINK_SECRET` (or a file in
`LYDIABOX_LINK_SECRET_FILE`, 16 bytes or more). Both ends prove the secret
before the link carries the RPC (port 9000) and, in the other direction,
the connector broker (9001) and the LLM gateway tunnel (9002). Inside the
guest, local UNIX sockets (`/run/lydiabox/host-9001.sock` and
`host-9002.sock`) bridge to the host ports. The host end is the Go package
`internal/vmm/link`; the `instabox` driver uses it.

## InstaBox machines (`instabox`)

The `instabox` driver runs the guest on an [InstaBox](https://instabox.sh)
machine: a hosted Firecracker VM (`linux/amd64`) with the agent files on
its persistent `/data` disk. It needs `LYDIABOX_STORAGE_MODE=provider`,
an API key, and the snapshot of the imported guest image
([docs/instabox.md](instabox.md)):

```sh
LYDIABOX_STORAGE_MODE=provider LYDIABOX_VM_DRIVER=instabox \
LYDIABOX_INSTABOX_API_KEY_FILE=~/.instabox-key LYDIABOX_INSTABOX_SNAPSHOT=sn_... \
LYDIABOX_VM_CPUS=2 LYDIABOX_VM_MEM_MB=4096 \
LYDIABOX_CLOUDFLARE_TURN_KEY_ID=... LYDIABOX_CLOUDFLARE_TURN_API_TOKEN=... LYDIABOX_WEBRTC_RELAY_ONLY=true \
./dist/lydiabox up
```

The first use makes the machine `lbx-<hash of the tenant>` from the
snapshot; later starts find it again. The driver writes the guest settings
to `/data/.lydiabox/guest.env`, publishes the link port as a private port,
and reaches the guest over the guest link with the port token. The API
key, LLM keys, and refresh tokens never go to the machine. The cell pauses
the machine after `LYDIABOX_IDLE_TIMEOUT`; while the cell uses it, an
InstaBox activity lease keeps InstaBox's own idle pause away. The size is
an InstaBox size (2/4096, 4/8192, 8/16384, 16/32768, 32/65536). A machine
gets no inbound UDP, so the desktop stream needs a TURN relay on TCP or TLS.
`lydiabox instabox status` shows the machine; only
`lydiabox instabox destroy -confirm <machine ID>` deletes it and its disk.

To boot and check the `chv` driver on a KVM host (also nested in Lima on a Mac), see [docs/kvm-test.md](kvm-test.md).
For an amd64 host, see [step 9](kvm-test.md#9-amd64-kvm-host); to check GPU passthrough, use the checklist in [docs/kvm-test.md](kvm-test.md#10-gpu-passthrough-vfio).

## Docker fallback (`docker`)

Without `/dev/kvm` (for example on a VPS without nested virtualization),
the same desktop runs as a container. Build the image once:

```sh
make guest-image          # lydiabox/guest:latest: Chrome, Blender, harnesses
make guest-image-slim     # lydiabox/guest:slim: Xvfb, Xfce, terminal, ffmpeg
```

Set `LYDIABOX_DOCKER_IMAGE` to use the slim image. The container shares
`/home/agent` and `/workspace` through bind mounts of the JuiceFS mount.
Stop keeps the container, so changes to its root filesystem (`apt install`,
`/etc`) persist across stop and wake, as with `chv`. `/tmp` is empty
on each boot. LydiaBox creates a new container (and loses those changes)
when the image, the VM settings, or the guest binary changes, or when you
stop with `{"resetRoot": true}` (`POST /api/v1/vm/stop`).

## macOS and hosts without FUSE

The JuiceFS mount needs FUSE. On macOS, install macFUSE, or run LydiaBox in
a privileged Linux container that has FUSE and its own Docker engine:

```sh
make release
docker run -d --privileged --name lydiabox -p 8080:8080 \
  -v "$PWD/dist:/opt/lydiabox:ro" --env-file .env docker:28-dind
docker exec lydiabox apk add --no-cache fuse fuse3
docker exec -d lydiabox /opt/lydiabox/linux-arm64/lydiabox up
```

Use `linux-amd64` on an Intel Mac. Load the guest image into that engine
with
`docker save lydiabox/guest:slim | docker exec -i lydiabox docker load`.
[docs/conformance.md](conformance.md) records a full run of this
setup.

## GPU passthrough for Blender (`chv`)

1. Enable the IOMMU in the firmware and on the kernel command line
   (`intel_iommu=on` or `amd_iommu=on`, plus `iommu=pt`).
2. Find the GPU and every device in its IOMMU group:
   `lspci -nn | grep -i vga` and `ls /sys/bus/pci/devices/0000:01:00.0/iommu_group/devices`.
3. Bind each device of the group to `vfio-pci`:

   ```sh
   modprobe vfio-pci
   echo vfio-pci > /sys/bus/pci/devices/0000:01:00.0/driver_override
   echo 0000:01:00.0 > /sys/bus/pci/devices/0000:01:00.0/driver/unbind
   echo 0000:01:00.0 > /sys/bus/pci/drivers_probe
   ```

4. Set `LYDIABOX_GPU_PCI_ADDR=0000:01:00.0` and restart `lydiabox up`.
   Cloud Hypervisor attaches the device; install the guest GPU driver in
   the VM (it persists in the overlay).
