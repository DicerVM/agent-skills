# Cold Forking Prepared VMs

Cold forking commits the disk of a stopped, persistent source VM, then starts
new VMs from that immutable disk state. Use it when setup is expensive
or every job should start from the same known state.

## Requirements and boundaries

Cold forking requires a stopped, persistent source VM. Commits and forks are
devmapper snapshots of the source VM's disk. Disk commits and forks require
bridge or isolated groups, including for no-NIC VMs; CNI and macvtap groups
cannot commit or fork.

Cold forking is different from suspend/restore: only disk state is reused;
processes, sockets, and RAM are not.

Before committing or relaunching, confirm that the source VM reports `Stopped`.
Read the [shutdown and status check](shutdown.md)
before issuing shutdown. Start its deadline before the request using the
daemon's configured grace period plus the acknowledgement and cleanup margin.
Use the same deadline when checking the stopped state after the request returns.

Request `--network none` for each offline disk fork.
Omitted or empty uses host-group networking, regardless of the source VM's
attachment. No-NIC forks accept no explicit IP or firewall overrides;
allow/drop overrides require a networked VM in an isolated group.
Read [offline-vms.md](offline-vms.md) for the online preparation → offline
fork recipe. Use separate DicerVM Proxy clients when a forked VM needs
selective network access. Offline VMs cannot reach the proxy.

DicerVM allocates the forked VM's hostname. Pass the commit ID to
`dicer vm fork` and read the hostname from its response. Use tags for job,
tenant, or workflow identity.

## Agent-safe workflow

Work through these stages separately, including the shutdown wait before
committing.

Use JSON for every value consumed by automation. Pick a bridge or isolated
host group, then look for a cached disk commit before
doing any setup:

```bash
set -e -o pipefail
# Replace with an existing bridge or isolated host group.
GROUP=sbox
WORKFLOW=cold-fork-arkade
CACHE_KEY=arkade-go-v1

COMMIT=$(dicer vm commit list \
  --cache-key "$CACHE_KEY" \
  --json | jq -r '.[0].commit_id // empty')
```

On a cache miss, launch and prepare a persistent source VM. Give every VM a
descriptive tag:

```bash
set -e -o pipefail
if [ -z "$COMMIT" ]; then
  SOURCE_VM=$(dicer vm add "$GROUP" \
    --persistent \
    --tag "workflow=$WORKFLOW" \
    --tag role=source \
    --wait \
    --json | jq -r '.hostname')

  dicer vm exec "$SOURCE_VM" -- \
    "sudo arkade system install go"

  dicer vm exec "$SOURCE_VM" -- \
    "git clone https://github.com/alexellis/arkade /home/ubuntu/arkade && \
     cd /home/ubuntu/arkade && \
     /usr/local/go/bin/go build -mod=vendor -o ./arkade"
fi
```

Read `config.shutdown_timeout` from the active daemon's YAML
before stopping the VM for a commit. If the config is unavailable, state the
wait you assume. For a new source VM, follow the
[shutdown and status check](shutdown.md)
with `VM_REF="$SOURCE_VM"` to issue shutdown and wait for `Stopped`.
Run the commit block below only after that check succeeds:

```bash
set -e -o pipefail
if [ -z "$COMMIT" ]; then
  dicer vm describe "$SOURCE_VM" --json | jq -e '.status == "Stopped"' >/dev/null
  COMMIT=$(dicer vm commit "$SOURCE_VM" \
    --cache-key "$CACHE_KEY" \
    --tag "workflow=$WORKFLOW" \
    --json | jq -er '.commit_id')
fi
```

The cache is for the complete committed disk, not individual layers. The
caller owns invalidation: include the base image, toolchain, setup-script, or
lock-file version in the key, and change it when those inputs change.

On a cache hit, skip preparation and commit; fork immediately:

```bash
FORKED_VM=$(dicer vm fork "$COMMIT" \
  --tag "workflow=$WORKFLOW" \
  --tag role=fork \
  --json | jq -r '.hostname')

dicer vm exec "$FORKED_VM" -- "hostname && cat /etc/machine-id"
```

Each child receives its own allocated hostname, guest hostname, and machine
ID. Networked children also receive their own IP/MAC identity; offline
children have no NIC or IP lease. Do not use SSH host-key presence as a
generic identity check.

## Fork with no egress

Use `dicer vm fork "$COMMIT" --network none` for a disk fork without a NIC.
The commit can come from an online source VM; see the complete [offline workflow](offline-vms.md#prepare-online-then-fork-offline).
Use the proxy workflow below when a forked VM needs selective egress.

### Isolated networking

Use these firewall flags for a networked VM in an isolated group;
do not combine them with `--network none`:

```bash
FORKED_VM=$(dicer vm fork "$COMMIT" \
  --tag "workflow=$WORKFLOW" \
  --tag role=restricted-fork \
  --no-allow \
  --drop 0.0.0.0/0 \
  --json | jq -r '.hostname')
```

The DROP is applied outside the guest. For partial access, replace the empty
allow list with explicit `--allow` entries, such as an inference server on the
LAN. For path, method, credential, and TTL controls, use the companion
`use-dicer-proxy` skill.

### Host group forced through DicerVM Proxy

For networked VMs needing policy-controlled egress, first configure the whole
host group so DicerVM Proxy is its only egress path (see the companion
`use-dicer-proxy` skill; the proxy listens on `192.168.222.1` by default). Omit
`--network` for both VMs to use host-group networking. Use
this order instead of the source VM preparation above:

```bash
set -e -o pipefail
SOURCE_VM=$(dicer vm add "$GROUP" \
  --persistent \
  --tag "workflow=$WORKFLOW" \
  --tag role=source \
  --wait \
  --json | jq -r '.hostname')

HOT_CLIENT="source-$SOURCE_VM"
HOT_TOKEN=$(dicer proxy client create "$HOT_CLIENT")
dicer proxy allow "$HOT_CLIENT" --host '*'

dicer vm exec \
  --uid 0 \
  --env HTTP_PROXY="http://:$HOT_TOKEN@192.168.222.1:3128" \
  --env HTTPS_PROXY="https://proxy:$HOT_TOKEN@192.168.222.1:3129" \
  "$SOURCE_VM" -- "arkade system install go"

dicer proxy client delete "$HOT_CLIENT"
```

Follow the [shutdown and status check](shutdown.md)
with `VM_REF="$SOURCE_VM"` to issue shutdown and wait for `Stopped`.
Run the commit block below only after that check succeeds:

```bash
set -e -o pipefail
dicer vm describe "$SOURCE_VM" --json | jq -e '.status == "Stopped"' >/dev/null
COMMIT=$(dicer vm commit "$SOURCE_VM" \
  --cache-key "$CACHE_KEY" \
  --tag "workflow=$WORKFLOW" \
  --json | jq -er '.commit_id')

FORKED_VM=$(dicer vm fork "$COMMIT" \
  --tag "workflow=$WORKFLOW" \
  --tag role=fork \
  --wait \
  --json | jq -r '.hostname')

COLD_CLIENT="fork-$FORKED_VM"
COLD_TOKEN=$(dicer proxy client create "$COLD_CLIENT")
# Allow only the destinations this VM needs. The new client denies all by default.
```

Pass `HOT_TOKEN` only as an environment value while preparing the source VM.
Do not install it into the source VM’s disk before committing, because every fork
inherits that disk. Delete the hot client when preparation finishes. Give the
fork `COLD_TOKEN` after launch, either per command or through the guest proxy
helper. A client with no allow rules is fully denied; a client with a small
rule set is a restricted profile. Use a unique client per VM so audit,
revocation, and policy remain isolated. The host-group firewall remains the
same for every VM in the group; the client token selects policy at DicerVM Proxy.

Do not store reusable credentials or confidential inputs in the source VM. Copy
them into the forked VM after launch, or keep them on the host and inject
short-lived access through DicerVM Proxy.

## Concurrent platform workflows

The daemon serialises commits which use the same cache key and rejects a
different commit trying to claim an existing key. It does not prevent two
callers from both preparing a source VM after a simultaneous cache miss.
Coordinate the initial VM preparation, then let all jobs reuse the
winning commit.

Forks can run concurrently. Capture each JSON response independently and use
its `.hostname`; do not infer names or scan `vm list` for the newest VM.

## Cleanup

When a persistent forked VM is no longer needed, delete it explicitly:

```bash
dicer vm delete "$FORKED_VM"
```

For a disposable source VM, `dicer vm delete "$SOURCE_VM"` after a
successful commit leaves the commit reusable. Keep a requested source VM
stopped and available unless the workflow calls for its removal. Never delete a VM
using a commit's historical `source_hostname`, which may now belong to another VM. After deleting
all forked children, remove the commit when it is no longer needed:

```bash
dicer vm commit delete "$COMMIT"
```

Deleting a commit while its source or children still depend on it is rejected.

## Existing installations

When cold forking was added after the host was set up, rebuild DicerVM from
source and refresh the locally cached guest images before testing:

```bash
sudo dicer image wipe
```

Launch new VMs afterwards so the updated guest agent is used. Do not delete
VMs whose disks contain data the user wants to keep.
