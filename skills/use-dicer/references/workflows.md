# Common Workflows

Worked recipes that combine the core `dicer vm` commands. Copy-paste starting points — adapt host group names, paths, and ports to the task.

## Run E2E tests in isolation

```bash
WORKFLOW=e2e-$(date +%Y%m%d-%H%M%S)
VM_NAME=$(dicer vm add sbox --tag "workflow=$WORKFLOW" | awk '/Hostname:/ {print $2; exit}')
dicer vm ready "$VM_NAME"
dicer cp -r ./project/ "$VM_NAME":/home/ubuntu/project/
dicer vm exec "$VM_NAME" --cwd ~/project -- "npm install && npm test"
dicer cp -r "$VM_NAME":/home/ubuntu/project/test-results/ ./results/
dicer vm delete "$VM_NAME"
```

## Remote Docker from your workstation

```bash
# Forward Docker socket
dicer vm forward VM_NAME -L /tmp/docker.sock:/var/run/docker.sock &
export DOCKER_HOST=unix:///tmp/docker.sock

# Use Docker normally — containers run in the VM
docker build -t myapp .
docker run -d -p 8080:8080 myapp
```

## Build Go/Rust in a Linux VM

```bash
WORKFLOW=build-$(date +%Y%m%d-%H%M%S)
VM_NAME=$(dicer vm add sbox --tag "workflow=$WORKFLOW" | awk '/Hostname:/ {print $2; exit}')
dicer vm ready "$VM_NAME"
dicer cp -r ./myproject/ "$VM_NAME":/home/ubuntu/myproject/
dicer vm exec "$VM_NAME" --cwd ~/myproject -- "make build"
dicer vm cp "$VM_NAME":/home/ubuntu/myproject/bin/app ./bin/app-linux
dicer vm delete "$VM_NAME"
```

## Quick k3s cluster

```bash
WORKFLOW=k3s-$(date +%Y%m%d-%H%M%S)
VM_NAME=$(dicer vm add sbox --tag "workflow=$WORKFLOW" | awk '/Hostname:/ {print $2; exit}')
dicer vm ready "$VM_NAME"
# Install arkade (not shipped in the dicer-systemd image), then the Kubernetes CLIs.
# Default install path is ~/.arkade/bin.
dicer vm exec "$VM_NAME" -- "curl -SLs https://get.arkade.dev | sudo bash"
dicer vm exec "$VM_NAME" -- "arkade get k3sup kubectl helm"
# Prefer k3sup for single-node installs (matches the use-k3sup skill's golden
# rule); fall back to the raw installer only when k3sup is unavailable:
dicer vm exec "$VM_NAME" -- "~/.arkade/bin/k3sup install --local --context default"
# Alternative: dicer vm exec "$VM_NAME" -- "curl -sfL https://get.k3s.io | sh -"
dicer vm ready "$VM_NAME" --userdata --timeout 2m
dicer vm forward "$VM_NAME" -L 6443:127.0.0.1:6443 &
dicer vm cp "$VM_NAME":/etc/rancher/k3s/k3s.yaml ./k3s.yaml
export PATH=$PATH:$HOME/.arkade/bin
KUBECONFIG=./k3s.yaml kubectl get nodes
```

### Merging the kubeconfig into `~/.kube/config`

The copied `k3s.yaml` has `server: https://127.0.0.1:6443` and names its cluster, context, and user all `default`. That is fine standalone (the `KUBECONFIG=./k3s.yaml` line above), but to fold it in alongside your other clusters:

- **Server address.** Keep the `dicer vm forward -L 6443:127.0.0.1:6443` running, or rewrite it to the VM's IP (from `dicer vm list`, reachable in bridge mode):
  ```bash
  sed -i 's#127.0.0.1:6443#<VM_IP>:6443#' ./k3s.yaml
  ```
- **Merge.** The clean way is to provision with `k3sup`, which renames the cluster/context/user and merges atomically — `k3sup install ... --merge --local-path ~/.kube/config --context dicer-vm` (or `k3sup get-config --merge` for an existing cluster). See the `use-k3sup` skill. A raw `curl | sh` install gives a standalone file you would otherwise have to merge by hand, carefully renaming the three `default` entries so they do not clobber an existing `default` context.

For Kubernetes bootstrap workflows, prefer pulling toolchain CLIs via `arkade` (for example `arkade get k3sup kubectl` and `arkade get helm`) rather than external ad-hoc installers. Keep in mind the binaries are under `~/.arkade/bin`.

Do not start cluster accessibility flows (such as `kubectl port-forward`) inside `userdata`. Use `userdata` only for setup/bootstrap tasks, then use `dicer vm forward` from the host after VM readiness for host access.

Also avoid any blocking call inside `userdata`; keep it non-interactive and short-lived. Port-forwarding, shell sessions, and long-running daemons should be started after VM boot (use `dicer vm bg exec` for processes that need to survive client disconnect).

For more on `k3sup` provisioning, see the `use-k3sup` skill.

## Database testing

```bash
dicer vm exec VM_NAME -- "sudo apt update && sudo apt install -y postgresql"
dicer vm forward VM_NAME -L 5432:127.0.0.1:5432 &
psql -h 127.0.0.1 -U postgres
```

## SSH/SCP access

```bash
dicer vm forward VM_NAME -L 2222:127.0.0.1:22 &
ssh -p 2222 ubuntu@127.0.0.1 uptime
scp -P 2222 ./file.txt ubuntu@127.0.0.1:/tmp/
```

Use SSH/SCP only if the task explicitly requires them (e.g., external scripts that only accept SSH). Otherwise, prefer `dicer vm exec` and `dicer vm cp`.
