![image](https://dark-forge.com/wp-content/uploads/2025/03/Dark-Forge_word-logo.png)

# DarkForge-Infra

Ansible code for a small self-hosted platform running on four VPS nodes (2× Oracle Cloud ARM, 2× Hetzner).
Every service runs in Docker, all nodes are connected through a self-hosted NetBird mesh, and only one node faces the public web.

> **Note:** This is a sanitized public copy of my private repository, which lives on a self-hosted Forgejo instance reachable only over the NetBird mesh.
> For security reasons it does not mirror the private repo 1:1: host IPs are replaced with placeholders, the Ansible Vault is removed (see [Secrets](#secrets)) and CI workflows are not included.
> The roles, playbooks and architecture are otherwise the same code that runs in production.

## Architecture

```mermaid
flowchart LR
    Internet((Internet)) -->|443 via Cloudflare| Edge
    Internet -->|25 / 465 / 993| Compute

    subgraph Mesh["NetBird mesh 10.10.0.0/16"]
        Edge["ora-pro-edge-01<br/>Traefik, Authentik"]
        Mgmt["ora-pro-mgmt-01<br/>Forgejo + runner, Arcane, Beszel, WordPress"]
        Compute["htz-pro-comp-01<br/>Stalwart, Nextcloud, Vaultwarden, Calagopus"]
        VPN["htz-pro-vpn-01<br/>NetBird control plane"]
    end

    Edge -->|mesh| Mgmt
    Edge -->|mesh| Compute
    VPN -.->|control plane| Edge & Mgmt & Compute
```

| Host | Group | Role | Services |
| --- | --- | --- | --- |
| `ora-pro-edge-01` | `edge` | Public entry point | Traefik, Authentik |
| `ora-pro-mgmt-01` | `management` | Tooling and CI | Forgejo + Actions runner, Arcane (server), Beszel (hub), WordPress |
| `htz-pro-comp-01` | `compute` | Application workloads | Stalwart mail, Nextcloud AIO, Vaultwarden, Calagopus |
| `htz-pro-vpn-01` | `vpn` | Mesh control plane | NetBird management/signal/relay + dashboard |

Every node also runs the baseline: hardened `ansible` user, Docker, NetBird peer, Beszel agent and Arcane agent.

## Security design

- **Single public edge.** Only the edge node serves HTTPS. Backends are reached by Traefik over the NetBird mesh, not over the public internet.
- **Cloudflare in front.** Traefik only trusts `X-Forwarded-*` from Cloudflare IP ranges. Certificates come from Let's Encrypt via the Cloudflare DNS-01 challenge, so no port 80 is open.
- **Mesh-only admin panels.** Internal tools (`*.vpn.dark-forge.com`: Arcane, Forgejo, Beszel, Backrest) sit behind a `mesh-only` IP allow-list middleware (`10.10.0.0/16`).
- **SSO.** Authentik is the OIDC provider. Arcane, for example, maps an Authentik group to its admin role.
- **Mail bypasses the proxy on purpose.** SMTP/IMAPS ports go straight to Stalwart on the compute node, since Traefik is only used for its web UI.
- **Secrets** are kept in Ansible Vault. The vault password is fetched from the OS keychain (`vault-client.sh`) and never stored in the repo.
- **Pinned images.** Container versions are pinned and updated through Renovate PRs, not `:latest` auto-pulls. Exceptions are listed in `TODO.md`.

## Repository layout

```
inventory/
  hosts.yml                 # groups and hosts (public copy uses placeholder IPs)
  group_vars/<group>/       # per-group vars; host_services lists the roles a group runs
  group_vars/all/vault.yml  # Ansible Vault (not committed, see vault.yml.example)
  host_vars/<host>.yml      # mesh IP and per-host overrides (e.g. netbird_mode, arcane_mode)
playbooks/                  # entry points, see below
roles/                      # one role per service + baseline roles (common, docker, netbird, ...)
renovate.json               # dependency update rules
```

## Playbooks

| Playbook | What it does | Disruptive? |
| --- | --- | --- |
| `site.yml` | Full desired state: baseline on every node, then each role from the group's `host_services` | No, safe to run from CI |
| `bootstrap.yml` | First run on a new node (user, keys, Docker, NetBird, agents), then chains into `patch.yml` | Can reboot |
| `patch.yml` | `apt full-upgrade`, reboots if required, one host at a time (`serial: 1`) | Yes, reboots |
| `maintenance.yml` | apt update and autoremove only | No |
| `traefik_update.yml` | Pushes Traefik config and dynamic routes to the edge | No |

```sh
ansible-playbook playbooks/site.yml                       # converge everything
ansible-playbook playbooks/site.yml --tags traefik        # one service
ansible-playbook playbooks/bootstrap.yml --limit <host>   # onboard a new node
ansible-playbook playbooks/patch.yml --limit 'all:!edge'  # patch, keep the edge up
```

Adding a service to a node means adding it to that list. Baseline roles must not be listed in `host_services`, otherwise they run twice.

## Conventions

- Every playbook starts with a short comment block: what it does, which roles it uses, important vars, and whether it restarts or reboots anything.
- Playbooks must be CI-ready: no `vars_prompt`, idempotent, change only what needs changing (this is implemented to some extend. See `TODO.md`).
- A new service always gets its own role; plain playbooks are kept for one-off operations.
- Container config changes trigger handlers that restart only the affected stack.

## Secrets

Real secrets live in `inventory/group_vars/all/vault.yml`.

```sh
cp inventory/group_vars/all/vault.yml.example inventory/group_vars/all/vault.yml
# fill in the CHANGEME values, then
ansible-vault encrypt inventory/group_vars/all/vault.yml
```

## Roadmap

Open work is tracked in [`TODO.md`](TODO.md). Highlights:

- CrowdSec + Coraza (OWASP CRS) WAF on the edge
- Split the vault per group so each host only reads its own secrets
- Template the remaining hard-coded mesh IPs in Traefik routes from `hostvars`
- Automate the NetBird control-plane deployment (server role)
- Borgmatic / crontab backups with a recency check
