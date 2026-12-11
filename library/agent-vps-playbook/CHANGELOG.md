# Changelog

## 1.0 (2026-12-11)
First public release, free. Both documents tested end to end on a fresh Hetzner
server, including the Appendix A bootstrap and the hardening of an existing
server.

## 0.7 (2026-12-11)
- Cloudflare zone settings: HTTPS only, TLS 1.2+, HSTS without preload (5.5).
- Decommissioning an app in four layers (5.6).
- Safe Docker cleanup; never `system prune --volumes` on a schedule (7).
- Ubuntu Pro steps (8.1); logrotate and retention for app data (9.2).
- Passwordless sudo for the agent is a decision, not a default (9.4).
- More app checks: OAuth state, source maps, CORS, unauthenticated writes (9.6).
- Systemd hardening with `systemd-analyze security` (9.8); six new anti-patterns.

## 0.6 (2026-12-11)
- SSH: root login off and `AllowUsers` as the default (4).
- Match third-party update repos on origin only (8.2).
- Private apps behind Cloudflare Access (9.7); apps as systemd services (9.8).
- Ubuntu 26.04 on Hetzner: cloud-init and sudo-rs (Appendix A).

## 0.5 (2026-12-07)
- Automatic nightly reboot when needed, with a post-boot report (8.3).

## 0.4 (2026-11-09)
- Split into a human guide (GUIDE.md) and the agent playbook; hardened procedures.

## 0.3 (2026-11-09)
- Checks for the apps behind the tunnel (9.6); what the tunnel does not solve.

## 0.2 (2026-11-04)
- Restrictive tailnet policy: servers cannot reach the human's own devices (2).

## 0.1 (2026-10-23)
- First draft: audit, Tailscale, firewalls, SSH, tunnel, Docker, updates,
  backups, memory, Hetzner server choice, anti-patterns.
