# DicerVM Agent Skills

[Agent Skills](https://agentskills.io/) that teach coding agents to use
[DicerVM](https://github.com/DicerVM/dicervm), which runs Firecracker
microVMs on Linux. The skills use the `dicer` CLI. Documentation: https://dicervm.github.io

This repository is a fork of
[slicervm/agent-skills](https://github.com/slicervm/agent-skills), adapted
for DicerVM.

## Install in Claude Code

```bash
/plugin marketplace add DicerVM/agent-skills
/plugin install use-dicer@dicer
/plugin install use-dicer-worktrees@dicer
/plugin install use-dicer-proxy@dicer
/plugin install use-docker@dicer
/plugin install use-s3-rustfs@dicer
/plugin install use-k3sup@dicer
```

Install only the plugins you need. `use-dicer-worktrees`, `use-dicer-proxy`
and `use-s3-rustfs` assume `use-dicer` is also installed. Claude Code
exposes plugin skills under their plugin namespace, for example
`/use-dicer:use-dicer`.

The skills that are not published as plugins can be copied into an agent's
skills directory, for example:

```bash
git clone https://github.com/DicerVM/agent-skills.git
cp -r agent-skills/skills/use-k3s .claude/skills/
```

## Skills

- `use-dicer`: launch, name, tag and manage DicerVM microVMs; run commands, copy files, forward ports, project workspaces, cold forks, agent sandboxes and daemon setup.
- `use-dicer-worktrees`: move a git worktree or repository into a VM with a self-contained `.git` and pull commits back.
- `use-dicer-proxy`: filter, audit and inject secrets into HTTP(S) egress from VMs with the DicerVM proxy.
- `use-docker`: install Docker Engine on Ubuntu, Debian or a DicerVM VM with Docker's official installer.
- `use-s3-rustfs`: run RustFS, an S3-compatible object store, in a VM and use it from boto3, aws-cli or mc.
- `use-k3sup`: provision single-node and HA K3s clusters with k3sup and k3sup-pro.
- `use-k3s`: install a single-node K3s cluster in a VM with k3sup and verify it with a LoadBalancer smoke test.
- `install-openfaas-standard`: install OpenFaaS Standard on single-node K3s and test a Python function.
- `use-xvfb-terminal-recording`: record a terminal or TUI session in a VM as video with Xvfb, xterm and ffmpeg.
- `use-dual-terminal-race`: record two coding agents in two VMs side by side on a host Xvfb display.

## License

MIT, see [LICENSE](LICENSE).
