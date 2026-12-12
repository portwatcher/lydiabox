# Implementation status

| Area | State |
| :--- | :--- |
| Storage, File API, WebDAV | Done; tested end to end |
| Provider storage mode (files on the machine disk) | Done; tested against an in-process guest daemon; not yet run on a hosted machine |
| Docker VM driver, guest daemon, sessions | Done; tested end to end |
| Cloud Hypervisor driver | Done; verified on real KVM (arm64, nested KVM in Lima; amd64, nested KVM on Google Cloud; see [docs/kvm-test.md](kvm-test.md)); GPU passthrough untested |
| magpie gateway, harness sessions | Done; harness formats partly inferred |
| Harness subscriptions (Claude, ChatGPT, Antigravity) | Done; tested against a fake magpie; real-account checklist in [docs/subscriptions-manual-test.md](subscriptions-manual-test.md) |
| Connectors | Done; tested against fake provider APIs; full real-provider checklist passed on GitHub ([results](conformance.md#connector-run-github-real-provider)); real-provider checklist in [docs/connectors-manual-test.md](connectors-manual-test.md) |
| Virtual S3 gateway | Done, on the main port (`/s3`, SigV4 verified and re-signed); tested end to end |
| Remote access (Cloudflare Zero Trust) | Done; tested against a fake Cloudflare API, a fake JWKS, and a fake cloudflared; real-account checklist in [docs/remote-access-manual-test.md](remote-access-manual-test.md) |
| InstaBox client, image, and `instabox` driver (LydiaBox Cloud) | Client and driver tested against a fake InstaBox API whose machines run the real guest daemon (`lydiabox up` as a cell, end to end); image built for linux/amd64 and container-tested with Docker; partly checked on a real InstaBox machine ([results](instabox.md#verified-on-a-real-machine-2026-11-16)); full checklist in [docs/instabox.md](instabox.md#first-check-with-a-real-account) |

Details and open items: [docs/conformance.md](conformance.md).
