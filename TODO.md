# TODO

## P0 — Broken or leaking (do first)

- [ ] **NetBird role breaks `site.yml`**: `when: netbird_mode = "peer"` uses `=` (assignment) → Jinja syntax error on every host
- [ X ] NetBird runs twice on vpn node (baseline + `host_services: [netbird]`)
- [ X ] arcane + beszel run twice on mgmt (baseline + `group_vars/management` `host_services`)
- [ x ] Move `host_services` from `group_vars/<group>` to `host_vars/<host>` — a second node in a group would inherit every service
- [ x ] Rotate remaining exposed credentials: NetBird setup key, Authentik secret key, DB passwords (Cloudflare token ✓ done)
- [ ] Split `group_vars/all/vault.yml` per group — every host currently reads every secret (Note: planned, also with roles restructuring)

## P1 — Core goal: isolate backends behind mesh, harden edge

- [ ] Switch inventory to mesh IPs and close public SSH (except vpn box) (Note: Not planned for now)
- [ x ] Traefik consolidation: edge takes over compute's routes, retire compute's Traefik. vpn box keeps its own proxy deliberately
- [ x ] Edge Traefik hardening:
  - [ x ] drop `docker.sock` mount + docker provider (all routes are file provider)
  - [ x ] scope `insecureSkipVerify` to the backends that need it, not global `serversTransport`
  - [ x ] remove dead `traefik-secure` labels from compose
- [ ] Hardcoded mesh IPs still in `dynamic/*.yml` (e.g. vaultwarden.yml) → make them templates using `hostvars[..].netbird_ip`
- [ ] CrowdSec + Coraza/OWASP CRS WAF; CrowdSec dashboard via self-hosted Grafana, not cloud console
- [ x ] Authentik: finish SSO setup, put it in front of services; fix Postgres high CPU
- [ ] NetBird: real server/peer separation — `tasks/server.yml` is empty, control plane still manual
- [ x ] Containers not restarted when config changes — add handlers (only `traefik.yml` notifies today)
- [ x ] apt daily timers are disabled → schedule `patch.yml` (CI/cron) or nothing gets security updates

## P2 — Reliability & maintainability

- [ ] `live-restore: true` + log rotation caps in `daemon.json` (docker role)
- [ x ] Pin remaining `:latest`: netbird dashboard + server, nextcloud-aio, calagopus valkey
- [ x ] WordPress: pin images, PHP updates
- [ x ] Renovate workflow (digest bumps as PRs). Arcane auto-update stays **off**
- [ x ] Role conventions: `defaults/main.yml` with `<role>_dir` everywhere; no hardcoded `/srv/core` or `owner: ubuntu` (traefik + ~10 roles)
- [ x ] `bootstrap.yml` chains into `patch.yml` → onboarding can reboot; decouple
- [ x ] Stalwart: finish migration, verify mailboxes/DKIM, decide on 587/443
- [ ] WordPress off `management` (bad neighbour to Forgejo/CI/Arcane) → edge or compute (Note: Planned, stronger server neede!)
- [ x ] Enrol remaining Arcane environments (edge, vpn)
- [ ] NetBird client version alignment across Mac/Windows/servers; disable client auto-update

## P3 — Services & docs

- [ ] Migrate to Ansible: Bookstack (#21 in Portainer), Bluemap (Note: 50% done)
- [ x ] Finish service installs (WordPress)
- [ x ] Add Forgejo role
- [ x ] Wildcard-only DNS for `*.vpn`; consider CoreDNS + NetBird match domain
- [ ] README: playbook table, host/group map, exposure column, break-glass notes
- [ ] draw.io diagrams of network/services
- [ ] `roles/provision` empty; `playbooks/create_role.yml` referenced in README doesn't exist
- [ x ] `common` role noise: `timedatectl` debug every run, `hwclock` with `ignore_errors`
- [ ] 

# Netbird
- [ ] move docker volume to a bind mount
- [ ] copy config and dash.env to ansible files dir
- [ ] pin Netbird compose to specific versions
- [ ] add Traefik role to VPN server

## Done

- [x] Traefik moved from compute to edge
- [x] Traefik dynamic files uploaded via fileglob
- [x] Backup identity in `ansible_authorized_keys`
- [x] Beszel images pinned
- [x] Cloudflare API token rotated
- [x] Migrated: Vaultwarden, Nextcloud
