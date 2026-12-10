# Base Images, Custom Images, and Userdata

## Published base image

DicerVM publishes one base image:

| Operating system | Architecture | Image | Default user |
|---|---|---|---|
| Ubuntu 24.04 (systemd, kernel 6.1, python3) | x86_64 | `ghcr.io/dicervm/dicer-systemd:6.1-x86_64-latest` | `ubuntu` |
| Ubuntu 24.04 (systemd, kernel 6.1, python3) | arm64 | `ghcr.io/dicervm/dicer-systemd:6.1-aarch64-latest` | `ubuntu` |

The image contains the root filesystem, the `dicer-agent` service, and the
kernel at `/boot/vmlinux`. DicerVM unpacks it into a containerd devmapper
snapshot and boots it with Firecracker. The `ubuntu` user (uid 1000) has
passwordless sudo; the root account is locked. Source of truth:
`images/README.md` in <https://github.com/DicerVM/dicervm>.

The image belongs to the **daemon configuration**, not an individual VM. Set
the top-level `config.image`, or a host group's own `image` to override it for
that group, before starting or restarting the daemon:

```yaml
config:
  host_groups:
    - name: sbox
      # other host-group settings
  image: ghcr.io/dicervm/dicer-systemd:6.1-x86_64-latest
```

Or select it while generating the configuration:

```bash
dicer new sbox \
  --image ghcr.io/dicervm/dicer-systemd:6.1-x86_64-latest \
  > dicer.yaml

# Start the daemon, then launch VMs from that host group.
sudo dicer up ./dicer.yaml
dicer vm add sbox
```

Do not pass `--image` to `dicer vm add`; that command creates a VM through an
already configured daemon. Use `apt` in userdata and provisioning commands,
and `ubuntu` when paths or SSH commands name the user explicitly.

## Building a custom image

1. Launch a VM with the default image
2. Customise it (install packages, configure services, etc.)
3. Export the disk to a new OCI image
4. Use the custom image in your config

```bash
# 1. Start a VM, customise it
VM_NAME=$(dicer vm add demo | awk '/Hostname:/ {print $2; exit}')
dicer vm ready "$VM_NAME"
dicer vm exec "$VM_NAME" -- "sudo apt update && sudo apt install -y docker.io nginx golang"

# 2. Export the disk
dicer disk export "$VM_NAME" --output my-custom-image.img

# 3. Use it in a daemon config
dicer new mygroup --image ghcr.io/myorg/my-custom-image:latest > dicer.yaml
# Or set config.image in existing YAML
```

In YAML config, set the top-level `image:` field inside `config`:

```yaml
config:
  host_groups:
    - name: mygroup
      # other host-group settings
  image: ghcr.io/myorg/my-custom-image:latest
```

## Userdata (cloud-init style bootstrap)

DicerVM supports userdata scripts — shell scripts that run once on first boot (similar to cloud-init). The script runs as root and is guarded by a marker under `/var/lib/dicer-agent` in the guest, so it only executes once per VM.

Guideline: keep `userdata` strictly non-interactive and non-blocking.
- Scope: package install, user setup, and system configuration only.
- Avoid any long-running or interactive commands.
- Never use `kubectl port-forward`, `dicer vm forward`, background process launch, or shell interactivity in `userdata`.

```bash
# Inline
dicer vm add demo --userdata '#!/bin/bash
apt-get update && apt-get install -y docker.io
systemctl enable docker'

# From file
dicer vm add demo --userdata-file ./setup.sh

# In dicer new
dicer new demo --userdata-file ./setup.sh > dicer.yaml
```

Wait for userdata to finish before running commands:

```bash
dicer vm ready demo-1 --userdata --timeout 5m
```
