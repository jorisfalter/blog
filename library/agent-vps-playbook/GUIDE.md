# The Agent VPS Playbook: guide for humans

Your private-by-default web VPS  
Version 1.0 — 11 December 2026 (matches PLAYBOOK.md 1.0). Free; see LICENSE.md.

## What you are building

This product helps you run websites and web APIs on a Hetzner Cloud server
without exposing SSH, Docker ports, databases, admin tools, or the web server
itself directly to the public internet.

The finished design has two doors:

1. **Tailscale** is the private door for you. You use it for SSH and private
   admin pages.
2. **Cloudflare Tunnel** is the public door for website visitors. Your server
   connects out to Cloudflare; Cloudflare does not dial a public web port on
   your server.

Hetzner's Cloud Firewall and Ubuntu's host firewall remain in place as
independent safety layers. If an app accidentally starts listening publicly,
the provider firewall should still drop the traffic.

~~~text
Your laptop ── Tailscale ───────────────► SSH and private admin pages

Website visitor ─► Cloudflare ─► Tunnel ─► 127.0.0.1:app-port

Public internet ──X──► SSH / Docker / database / origin web ports
~~~

The intended public inbound exception is Tailscale's UDP transport. ICMP may
also be allowed for network diagnostics. Neither is a public application.

## What is included

- **GUIDE.md** — this explanation and decision guide for the server owner.
- **PLAYBOOK.md** — the exact phased procedure for an AI agent with shell access.
- **LICENSE.md** — free to use on your own and your clients' servers.
- **CHANGELOG.md** — what changed in each version.

Read this guide first. Give the agent the playbook only after you have made the
decisions below.

## Who this is for

This design is a good fit when:

- you run ordinary websites, dashboards, APIs, webhooks or static browser apps;
- your DNS can be managed by Cloudflare;
- you want to administer the server from devices with Tailscale;
- your apps run in Docker or as systemd services and can listen on 127.0.0.1;
- you run Ubuntu 24.04 or 26.04 LTS;
- brief planned maintenance is acceptable.

Private apps fit too: an internal tool or a client portal with a fixed list of
users. Cloudflare Access then sits in front of the app and only lets in the
e-mail addresses you name, before anyone reaches the app's own login.

A client-side browser game or simulator also fits: JavaScript, WebAssembly,
terrain and other assets are still delivered over HTTPS. Performance then
mostly depends on asset size, browser/GPU work, caching and CDN configuration,
not on opening a game port.

## Who should not use the default design unchanged

Stop and get a network design for your exact protocol if you run:

- a public mail server;
- a realtime multiplayer server that requires inbound UDP or arbitrary TCP;
- SIP/VoIP, a VPN endpoint other than Tailscale, or peer-to-peer software;
- Kubernetes or a multi-node cluster;
- a third-party service that must connect directly to your origin IP;
- a service whose users cannot access it through HTTP(S) or Cloudflare.

The answer may still use Hetzner, Tailscale and Cloudflare, but it will need
documented firewall exceptions. Do not open a port merely to make an error go
away.

## What you need

Before starting, collect:

- a Hetzner Cloud account and project;
- a domain whose DNS is or can be moved to Cloudflare;
- a Tailscale account;
- for private apps: Cloudflare Zero Trust (the free plan covers small teams);
- an SSH key on your computer;
- a laptop or other device from which you can test Tailscale access;
- an off-server backup destination, such as Backblaze B2 or a Storage Box;
- one notification destination: email, ntfy, Telegram or equivalent;
- a maintenance time and timezone.

The agent must have shell access, but it should not receive broad Cloudflare or
Hetzner credentials on a shared server. Run provider CLIs and OAuth on your own
computer whenever possible.

## Costs to expect

Check live prices before buying. The recurring categories are:

- the Hetzner server;
- a separately billed public IPv4 address;
- optional Hetzner daily backups;
- domain registration;
- off-server backup storage;
- possibly paid Cloudflare or Tailscale features, although the basic design can
  usually start on their free tiers.

Do not buy a server size from a copied price table. Availability and prices
change. Size mainly for RAM, disk and workload peaks; a tunnel does not make an
undersized application faster.

## The decisions only you can make

Fill this in before asking an agent to execute the playbook:

~~~text
Server name:
Hetzner project and location:
CPU architecture: x86 / ARM
Expected RAM:
Expected root-disk size:
Domains:
Operator identities allowed through Tailscale:
Server-to-server connections that are genuinely required:
Do any apps need public non-HTTP traffic?:
Do you need Mosh?:
Ubuntu version: 24.04 / 26.04
Docker or systemd services:
User(s) allowed to log in over SSH:
Private apps, and the e-mail addresses allowed in:
Ubuntu Pro (Livepatch, ESM): yes / no
Passwordless sudo for the agent: yes (accepted risk) / limited / no
Interactive agent sessions or stateless server?:
Automatic reboot or scheduled maintenance?:
Off-server backup destination:
Notification channel:
Maintenance timezone and quiet window:
~~~

If an answer is unknown, the agent must stop at the relevant **ASK** marker.

## The ten phases in plain language

1. **Audit first.** Record the OS, open sockets, Docker ports, SSH settings,
   updates, disk, memory and backups. Make no changes yet.
2. **Install Tailscale.** Prove a new SSH session works over the tailnet.
3. **Enable Ubuntu's firewall.** Deny inbound traffic by default and allow SSH
   only through the Tailscale interface.
4. **Harden SSH.** Keys only, root login off, and only the users you name may
   log in.
5. **Create the Cloudflare Tunnel.** Route each public hostname to a loopback
   app port. Turn on HTTPS-only, a minimum TLS version and HSTS per domain.
   When an app goes away, remove its app, route, DNS record and tokens.
6. **Attach the Hetzner firewall.** Allow only Tailscale UDP and diagnostic
   ICMP inbound; leave outbound unrestricted unless you have designed egress
   policy.
7. **Constrain Docker.** Bind published ports to loopback, rotate logs, use
   restart policies and pin third-party images by digest. Without Docker: one
   system user per app and a hardened systemd unit.
8. **Configure updates.** Security updates and Tailscale/cloudflared install
   daily. Reboots happen automatically at night when an update needs one, and
   you get one message after each boot saying whether everything came back.
9. **Add backups and alerts.** Copy validated database dumps off the server,
   protect memory, cap logs and notify a human when recovery is needed. Check
   each app's login, write endpoints and secrets, and put private apps behind
   Cloudflare Access.
10. **Verify from outside.** Scan IPv4 and IPv6, test DNS, public sites,
    Tailscale access and every intended exception.

Each technical phase in PLAYBOOK.md includes its own check and rollback.

## Safety rules for working with an AI agent

- The first run is read-only. Review the audit before approving changes.
- Never change SSH, Tailscale and both firewalls in one step.
- Before an access change, arm the automatic rollback in the playbook.
- Keep the current SSH session open while testing a new one.
- Never paste a reusable token into chat.
- A secret accidentally shown in chat or logs is considered exposed and should
  be rotated.
- Do not let the agent improvise around an **ASK** marker.
- Stop after three failed approaches to the same problem.
- Back up state before changing databases, images, network routes or disks.

## What “done” looks like

You should receive a table showing evidence for every row:

- no public TCP/application port answers on IPv4 or IPv6;
- Tailscale reaches the server directly or has an explained DERP fallback;
- SSH passwords and root login are disabled;
- every public domain redirects HTTP to HTTPS and sends HSTS;
- every private app shows the Cloudflare Access login first;
- servers cannot initiate connections to personal devices;
- every public hostname resolves through Cloudflare rather than to the origin;
- every app port is loopback-only or internal to Docker;
- no unexplained host-network container exists;
- security updates run automatically and reboots are tracked;
- third-party images have a reviewed digest and rollback reference;
- each stateful app has a validated off-server backup;
- one restore has actually been tested;
- disk, backup, reboot, OOM and tunnel failures reach a human.

“The website loads” is not proof that the server is private or recoverable.

## What this architecture does not solve

The tunnel does not repair an insecure application. A public site can still
have weak passwords, unauthenticated write endpoints, vulnerable dependencies,
unsafe uploads or an unlimited paid-AI endpoint. Cloudflare forwards allowed
requests to the app.

The design also does not protect against:

- a compromised provider or Tailscale account without device controls;
- secrets readable by every local agent;
- deletion of both the server and same-server backups;
- an untested restore procedure;
- malicious or vulnerable application code;
- cost abuse at an external API provider.

The agent playbook includes baseline checks for these risks, but each
application still needs its own security review.

## Maintenance after setup

Weekly:

- review security, infrastructure-package and reboot alerts;
- confirm the external uptime check is still reporting;
- investigate every OOM or earlyoom action.

Monthly:

- run the read-only audit again;
- update Docker and reviewed container digests in a maintenance window;
- reboot if required;
- compare services and containers before and after;
- scan externally again;
- remove unknown or expired tailnet devices.

Quarterly:

- restore one database from the independent backup;
- review all public hostnames and give each an owner and purpose;
- review Tailscale grants and provider-account members;
- remove retired apps, DNS records, tunnel routes and tokens.

## If something goes wrong

Do not repeatedly change settings. Identify which layer failed:

- no private SSH: Tailscale policy, device approval, UFW or SSH;
- public site down but SSH works: tunnel, DNS or the app;
- origin reachable by IP: provider firewall, host firewall or Docker binding;
- site slow: app/database/browser assets before server CPU;
- disk full: logs, images, caches, uploads or backups;
- memory pressure: identify the process before raising limits.

Use the rollback from the phase that just changed. If both SSH paths are lost,
use the Hetzner console or rescue system rather than weakening every firewall.

## Product boundary

This is the secure web-VPS foundation. Workload-specific performance belongs in
separate guides. A useful companion product for a browser flight simulator
would cover WebAssembly and Cesium bundle size, terrain/imagery licensing,
progressive asset loading, CDN cache rules, service-worker storage, browser GPU
profiling and low-cost static hosting. Those are different problems from VPS
hardening and should not make this foundation harder to follow.
