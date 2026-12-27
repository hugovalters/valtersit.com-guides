> 📖 **Original article:** [Automated Home Lab: Packer, Terraform, Ansible End-to-End](https://www.valtersit.com/guides/homelab/automated-home-lab-packer-terraform-ansible-end-to-end/)
> *Mirror of the full guide published on [valtersit.com](https://www.valtersit.com)*

---

Three weekends. That's how long it took to rebuild a 12-node lab after a single NVMe died. The PXE boot chain was undocumented, the kickstart server was on a VM that also died, and the "config" for half the nodes lived in someone's bash history. Nobody had a `git clone` that could resurrect the thing. That's the moment "automated" stops being a word you say in meetings and becomes a discipline.

This guide is for the homelabber who's outgrown SSH-and-vibes and wants a pipeline that survives a disk failure, a hypervisor reinstall, or a six-month hiatus. By the end you'll have a working Packer → Terraform → Ansible chain against Proxmox VE, a Makefile that runs it end-to-end, and a rebuild test you can actually pass.

:::note[TL;DR]
- **Packer** bakes golden images. **Terraform** owns VM lifecycle. **Ansible** owns everything inside the OS. Do not cross the streams.
- Use `for_each` over a locals map — one VM resource, N nodes. Copy-paste is how snowflakes are born.
- Secrets live in SOPS+age, encrypted in git. Never plaintext, never in Terraform variables committed to the repo.
- The real DR test is `git clone && make all`. If that doesn't work, you don't have automation — you have notes.
:::

## Prerequisites

- Proxmox VE 8.x host with an API token (root@pam is fine for a lab, but scoped tokens are better)
- Packer 1.10+, Terraform 1.7+, Ansible 2.16+ on a management VM or workstation
- `packer-plugin-proxmox` (install via `packer init`), `bpg/proxmox` Terraform provider
- An age keypair for SOPS (`age-keygen -o ~/.config/sops/age/keys.txt`)
- An Ubuntu 22.04 or 24.04 cloud image downloaded on the Proxmox host (or reachable via URL)

## Why Your "Automated" Home Lab Is a Lie (And How to Fix It)

Most labs I've seen run on a single command repeated by hand: `ssh root@node && apt install … && vim /etc/whatever`. It works for three nodes. At ten it collapses — every node is a snowflake, every drift is invisible, and the "I'll rebuild it someday" promise never gets cashed. The fix is architectural: separate **build-time** (Packer), **provision-time** (Terraform), and **configure-time** (Ansible).

```mermaid
flowchart LR
  A[Manual SSH] --> B[Snowflake node]
  B --> C[Undocumented drift]
  C --> D[Disk dies]
  D --> E[3 weekends of pain]

  F[Packer] -->|golden image| G[Terraform]
  G -->|VMs + cloud-init| H[Ansible]
  H -->|idempotent config| I[Reproducible lab]
```

The three-layer model: Packer produces an immutable base image; Terraform creates VMs from that image with cloud-init basics; Ansible converges the OS state after first boot. Each layer has a strict boundary — cross it and you get the worst of both worlds.

| Layer | Tool | Responsibility | Must NOT do | Idempotency expectation |
|---|---|---|---|---|
| Build-time | Packer | OS install, baseline packages, SSH hardening, monitoring agent | Per-host config, app secrets | Rebuildable from scratch |
| Provision-time | Terraform | VM existence, CPU/RAM/disk, NIC, cloud-init user/IP | Package installs, app config | Declarative state |
| Configure-time | Ansible | Users, packages, services, app config, per-host tuning | Create/destroy VMs | Strictly idempotent |

---

> **⚠️ TRUNCATED** — This is a shortened mirror.
> Full guide (with all configs, diagrams and examples): **[https://www.valtersit.com/guides/homelab/automated-home-lab-packer-terraform-ansible-end-to-end/](https://www.valtersit.com/guides/homelab/automated-home-lab-packer-terraform-ansible-end-to-end/)**
