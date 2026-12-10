# DicerVM Daemon Setup

DicerVM is **not a SaaS** — it needs a running daemon. When none is running on your machine or LAN, generate a config and start your own. (To connect to a daemon that *already* exists, see "Connecting to a daemon" in the main `use-dicer` skill.)

## Generate a config

```bash
dicer new HOSTGROUP > dicer.yaml
```

The reference config is `examples/dicer.yaml` in the DicerVM repository:

```yaml
config:
  host_groups:
    - name: sbox
      count: 0
      vcpu: 2
      ram_gb: 2
      network:
        bridge: brsbox0
        tap_prefix: sbox
        gateway: 192.168.137.1/24
  image: ghcr.io/dicervm/dicer-systemd:6.1-x86_64-latest
  hypervisor: firecracker
  api:
    port: 8080
    bind_address: 127.0.0.1
    auth:
      enabled: true
```

VM disks always use containerd's devmapper snapshotter; there is no
`storage:` choice to make. The host needs a devmapper thin pool, set up once
with `sudo scripts/setup-devmapper.sh --install --restart` from the DicerVM
repository.

Key flags for `dicer new`:

| Flag | Purpose |
|------|---------|
| `--count N` | Number of VMs to pre-launch (0 for API-only) |
| `--cpu N` | vCPUs per VM (default 2) |
| `--ram N` | RAM in GiB (default 4) |
| `--net isolated` | Isolated networking (no inter-VM traffic) |
| `--net macvtap` | LAN-direct — see [networking.md](networking.md#macvtap-mode-lan-direct) |
| `--cidr 192.168.137.0/24` | Network range — for macvtap, this is your LAN gateway (e.g. `192.168.1.1/24`) |
| `--address 192.168.1.50` | Pin a specific IP (repeatable, macvtap mode) |
| `--api-bind 127.0.0.1` | TCP bind (loopback) — auth on by default, keep it |
| `--socket ./dicer.sock` | Unix socket bind — auth off by default, keep it |
| `--image ghcr.io/...` | Daemon-wide rootfs image (default `ghcr.io/dicervm/dicer-systemd:6.1-x86_64-latest`); see [custom-images.md](custom-images.md#published-base-image) |
| `--ssh-key "ssh-ed25519 ..."` | Inject SSH key |
| `--import-user USERNAME` | Import SSH keys from GitHub |
| `--userdata-file ./setup.sh` | Userdata script |
| `--graceful-shutdown=false` | Fast teardown |
| `--shutdown-timeout 90s` | Writes `config.shutdown_timeout` (default `1m` when omitted). Used for graceful daemon shutdown and deletion, and after guest acknowledgement for individual VM shutdowns. |

## Exposing the API: TCP vs Unix socket

How you bind the API also fixes the auth setting — `--api-auth` defaults to on for TCP and off for Unix sockets. **Leave `--api-auth` alone**: never disable it on a TCP bind (that publishes an unauthenticated control plane), and never add it on a socket (filesystem permissions already gate it).

- **Local use only → Unix socket.** Bind with `--socket ./dicer.sock`. Access is gated by filesystem permissions and the socket isn't reachable off-box, so auth stays off. Clients just point `DICER_URL` at the socket path.
- **Local testing or a trusted LAN → TCP.** Use `--api-bind 127.0.0.1` for same-host clients, or `--api-bind 0.0.0.0` to reach the API from elsewhere on a trusted network. Auth stays on either way.
- **Public Internet → keep the API on loopback and front it.** Bind `--api-bind 127.0.0.1` and never expose `0.0.0.0` to the open Internet. Put a TLS terminator in front:
  - an [inlets](https://inlets.dev) tunnel — good behind NAT or without a public IP; inlets can terminate TLS for you; or
  - [Caddy](https://caddyserver.com) as a reverse proxy with automatic Let's Encrypt certificates, forwarding to the loopback API.

  See `docs/api-contract.md` in the [DicerVM repository](https://github.com/DicerVM/dicervm) for the API.

## ⚠️ Avoid CIDR and host group conflicts

Multiple DicerVM daemons can run on one host. **CIDRs and host group names must not overlap** across daemons — conflicts cause networking failures.

Before picking a CIDR range, check what's already in use:

```bash
# Check existing bridges and routes
ip addr show | grep -E "dicer|192\.168\.(137|138|139)"
ip route | grep 192.168

# Check for running dicer/firecracker processes
ps aux | grep -E "dicer|firecracker" | grep -v grep
```

Use distinct CIDRs per daemon (e.g. `192.168.137.0/24`, `192.168.138.0/24`, etc.) and unique host group names.

## Start a new daemon (local)

If no daemon is running, start one. **Check for conflicts first** — CIDRs and host group names must not overlap with any other running instance.

```bash
# Check for existing instances
ps aux | grep -E "dicer|firecracker" | grep -v grep
ip route | grep 192.168

# Generate config with a unique CIDR.
# Local-only daemon — Unix socket, auth off by default (don't add it).
dicer new sandbox --count=0 --graceful-shutdown=false \
  --socket=/tmp/dicer-sandbox.sock \
  --cidr 192.168.140.0/24 > sandbox.yaml

# Start daemon
sudo dicer up ./sandbox.yaml > /tmp/dicer.log 2>&1 &
echo $! | sudo tee /run/dicer.pid

export DICER_URL=/tmp/dicer-sandbox.sock
```

### Verify a newly published guest agent

For version-sensitive guest-agent testing, use a fresh daemon working
directory and do not trust an existing image lock, VM disk, or daemon process.
Before starting the test daemon:

1. Stop only the daemon started for the test.
2. Delete the old test VMs so their devmapper snapshots are removed.
3. With explicit user permission, run `sudo dicer image wipe`; this clears the
   host-wide image cache and may affect other DicerVM projects on the host.
4. Start the freshly built daemon so it pulls and locks the current published
   image.
5. Launch a new VM and record `dicer vm health VM --json`; do not assess guest
   compatibility until `agent_version` is the expected published version.

Updating only the host binary cannot update an agent already embedded in a
cached image or persistent VM disk.

The plain foreground form is just:

```bash
sudo dicer up ./dicer.yaml
```

The API token is written to `/var/lib/dicer/auth/token` on first start, and VM
console logs go to `/var/log/dicer/<hostname>.txt`.

## Run as a systemd service

For a host that should run DicerVM on boot and restart on failure, install a systemd unit. Running directly as `User=root` is simplest — DicerVM needs root for KVM and networking anyway, so this avoids a sudo wrapper and a sudoers change.

**Name the daemon's directory after its primary host group.** A `dicer.yaml` can define more than one host group, but `dicer new k3s` scaffolds the config around a primary host group `k3s` — name the directory to match, by convention. Keep the config and per-daemon `.dicer/` state together in `/root/k3s/`:

```bash
sudo mkdir -p /root/k3s
dicer new k3s > /root/k3s/dicer.yaml
```

Then generate, install, enable, and start the systemd unit:

```bash
sudo dicer service generate --install \
  --name dicer-k3s \
  --working-directory /root/k3s \
  --timeout-stop-sec 240
```

```bash
sudo journalctl -u dicer-k3s -f --output=cat      # follow logs
```

**Why a dedicated directory.** The daemon keeps its `.dicer/` state relative to `WorkingDirectory`. Pointing it at `/root/k3s` keeps the config and state for that daemon in one place. VM disks live in the containerd devmapper thin pool, so size the pool, not this directory, for VM storage.

**Size the systemd stop deadline for all running VMs.** For an existing daemon,
read the YAML used by the process serving the configured DicerVM endpoint.
Use its `config.shutdown_timeout`, or the one-minute default if the key is
absent. If the config is unavailable, state the assumed grace period.
With `graceful_shutdown` enabled, the daemon stops VMs sequentially. For each
amd64 VM, the daemon requests shutdown and waits within one `shutdown_timeout` budget.
If that request fails or the grace period expires, allow up to 5s for the
force-stop fallback. The separate 10s guest acknowledgement window applies
only to individual `dicer vm shutdown` requests. Add time for daemon cleanup.
With three VMs at the one-minute default, the 240s example allows `3 × (60s + 5s)` plus 45s of margin. If the daemon
suspends VMs on shutdown, also allow time for snapshots and fallback shutdown.
On arm64, daemon shutdown and deletion stop the VMM directly.

### Troubleshooting the service

A failure that wastes time if you do not know it:

- **Restart fails with `Bridge conflict: … already in use … Recovery options: --force`.** Stale bridge/tap state from a previous daemon that didn't shut down cleanly (a hard kill, an SSH-held foreground daemon that dropped, or a host crash). A clean `systemctl stop` releases the bridges, so this only bites after an unclean exit. Recover by adding `--force` to the unit's `ExecStart` (`dicer … up ./dicer.yaml --force`) so each start reclaims stale resources — safe at startup because no VMs are running yet.

To add more host groups, edit them into the same `dicer.yaml` — that does not need a new directory or unit. A second daemon is only warranted when you want genuine isolation (separate API socket, non-overlapping CIDR); then repeat with its own `/root/<hostgroup>/dicer.yaml` and a matching `--name dicer-<hostgroup>`. To stop or disable: `sudo systemctl stop dicer-k3s` / `sudo systemctl disable dicer-k3s`.

## Start a daemon on a remote machine over SSH

SSH into a remote/LAN machine, start DicerVM there, then use the REST API remotely:

```bash
# On the remote machine (via SSH)
ssh user@192.168.1.50
dicer new sandbox --api-bind 0.0.0.0 --api-port 8080 > sandbox.yaml
sudo dicer up ./sandbox.yaml &

# Back on your local machine — use the remote API
export DICER_URL=http://192.168.1.50:8080
export DICER_TOKEN_FILE=./remote-token  # copy token from remote /var/lib/dicer/auth/token

# Remote dicer endpoints typically already have pre-created VMs.
# Prefer reusing existing VMs from `dicer vm list` rather than creating new ones
# with `dicer vm add`, unless the user explicitly asks to create a VM.
dicer vm list --url "$DICER_URL" --token-file "$DICER_TOKEN_FILE"
```
