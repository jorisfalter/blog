# The Agent VPS Playbook: a private-by-default web VPS, run by AI agents

Version 1.0 (2026-12-11). Free; see LICENSE.md. Stack: Hetzner Cloud, Ubuntu
LTS (24.04 or 26.04), Tailscale, Cloudflare Tunnel, Docker or systemd services.

You are an AI agent with shell access to a Linux server, or about to create
one. This playbook lets you bring that server to a known-good state where
**no public TCP or application port answers**, while its websites still work
and its operator can still reach it from their own devices. The only intended
new inbound traffic at the provider firewall is Tailscale's UDP transport and
ICMP for network diagnostics. It also covers what keeps the server in that
state: updates, backups and alerts.

It is written for you, not for a human. The accompanying `GUIDE.md` explains
the architecture, decisions, costs and terms to the human operator. Read that
guide together before executing this file. Follow the phases in order. Each phase
has a goal, the commands, a check that must pass, and a rollback. Where you need
something only the human can give (a login, a token, a decision), the step is
marked **ASK**. Stop and ask; do not guess and do not work around it.

This playbook is distilled from a setup that runs two servers with ~50 sites and
a dozen long-running AI agent sessions. Every rule below exists because its
absence caused a real problem.

**Scope:** this default architecture is for HTTP(S) websites and web APIs. It
is not a drop-in design for a mail server, public game server, VoIP service,
arbitrary TCP/UDP protocol, Kubernetes cluster, or app whose provider must dial
the origin IP directly. Stop and design the required public network path with
the human instead of opening a port ad hoc.

---

## 0. Rules that apply to every phase

1. **Never lock the operator out.** Before any change that can cut access
   (firewall, SSH config, Tailscale), prove the new access path works and arm an
   automatic rollback (see 0.1). Losing access to a cloud server means a rescue
   console session for the human.
2. **Read before you write.** Run the Phase 1 audit first and show the human
   the result. Change nothing until they have seen it.
3. **Verify from outside.** A port scan run on the server itself proves nothing.
   Verify exposure from a machine that is *not* on the server and *not* going
   through the tailnet (see Phase 10).
4. **Secrets never go into git, chat logs, or files other agents can read.** Store
   tokens in root-only files (`chmod 600`), reference them by path. If a secret was
   pasted into a chat, tell the human it should be rotated.
5. **Back up a file before you edit it**: `cp -a FILE FILE.bak-$(date -u +%Y%m%dT%H%M%SZ)`.
6. **Log every change** (what, why, backup path, how to roll back) in a
   change log the human can read. A Markdown file in a private git repo works well.
7. **Do not switch Tailscale networks** (`tailscale switch`, `up`, `down`) on the
   human's own machine. It cuts their connection and every other session's. Ask.
8. **One concern per change.** Do not combine a firewall change with an app
   deploy. If something breaks you need to know which change did it.

### 0.1 The dead-man switch

Before any change that could cut your own access, schedule its undo, then cancel
the undo once you have confirmed you can still get in through a *new* session:

```bash
# arm: undo in 5 minutes unless cancelled
sudo systemd-run --unit=deadman --on-active=5m /bin/sh -c 'ufw disable; systemctl restart ssh'
# ... make the change, then open a NEW ssh session via the tailnet and run:
sudo systemctl stop deadman.timer
```

Adapt the undo command to the change (restore the `.bak` file, detach the cloud
firewall with the CLI, and so on).

---

## 1. Audit (read-only)

**Goal:** know the starting point. Run this on any existing server before
touching it, and again at the end. It is also how you check a server someone
else set up.

```bash
sudo bash -c '
echo "## OS";            lsb_release -ds; uname -r
echo "## Reboot needed"; ls /var/run/reboot-required 2>/dev/null && cat /var/run/reboot-required.pkgs 2>/dev/null || echo no
echo "## Pending";       apt list --upgradable 2>/dev/null | tail -n +2 | wc -l
echo "## Listening (not loopback, not tailnet)"
ss -tulpnH | awk "{print \$1, \$5, \$7}" | grep -vE "127\.0\.0\.|\[::1\]|100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.|fd7a:115c:a1e0"
echo "## ufw";           ufw status verbose 2>/dev/null || echo "ufw not installed"
echo "## Docker published ports"
docker ps --format "{{.Names}} {{.Ports}}" 2>/dev/null | grep -- "->" | grep -vE "127\.0\.0\.1:|\[::1\]:"
echo "## Docker host-network containers"
for id in $(docker ps -q 2>/dev/null); do
  [ "$(docker inspect -f "{{.HostConfig.NetworkMode}}" "$id")" = host ] && docker inspect -f "{{.Name}} network=host" "$id"
done
echo "## sshd";          sshd -T | grep -E "^(port|listenaddress|permitrootlogin|passwordauthentication|kbdinteractiveauthentication|x11forwarding|maxauthtries) "
echo "## sshd Match blocks"; grep -RniE "^[[:space:]]*Match[[:space:]]" /etc/ssh/sshd_config /etc/ssh/sshd_config.d 2>/dev/null || true
echo "## Tailscale";     tailscale status --self 2>/dev/null | head -1 || echo "not installed"
echo "## cloudflared";   cloudflared --version 2>/dev/null; command -v cloudflared; systemctl is-active cloudflared 2>/dev/null
echo "## Auto updates";  systemctl is-enabled unattended-upgrades 2>/dev/null; cat /etc/apt/apt.conf.d/20auto-upgrades 2>/dev/null
echo "## 3rd-party repos"; ls /etc/apt/sources.list.d/
echo "## Docker logs";   cat /etc/docker/daemon.json 2>/dev/null || echo "no daemon.json (logs unbounded)"
echo "## Disk";          df -h / | tail -1
echo "## Swap";          swapon --show
echo "## Sudo users";    getent group sudo; ls /etc/sudoers.d/
'
```

From a machine outside the server (not over the tailnet):

```bash
nmap -Pn -T4 --top-ports 1000 <PUBLIC_IPV4>
nmap -6 -Pn -T4 --top-ports 200 <PUBLIC_IPV6>      # if the server has IPv6
nmap -sU -Pn -T4 --top-ports 50 <PUBLIC_IPV4>      # no unexpected UDP service
nmap -sU -Pn -p 41641 <PUBLIC_IPV4>                # Tailscale: open or open|filtered
```

Report the result to the human as a table: item, current state, target state
(Section "Target state" below), action needed. Note: on some mobile and hotel
networks port 53 shows "open" on *every* address because the network intercepts
DNS. Scan a random address such as `1.2.3.4` once; if 53 is open there too,
ignore it.

### Target state

| Item | Target |
| --- | --- |
| Public TCP/application ports | none (all closed or filtered in an external scan) |
| Cloud firewall | attached; inbound only UDP 41641 and ICMP; outbound unrestricted |
| Host firewall (ufw) | default deny in; SSH allowed only on `tailscale0` |
| SSH | keys only; no passwords; reachable only via Tailscale |
| Tailnet policy | servers tagged; servers reach none of the human's own devices; device approval on |
| Websites | only via Cloudflare Tunnel; DNS = proxied CNAME to the tunnel |
| Docker | every published port bound to `127.0.0.1`; log rotation on |
| OS security updates | automatic daily |
| Third-party packages (Docker, Tailscale, cloudflared) | from their apt repos, updated automatically or in a monthly window |
| Pending reboot | never older than 7 days; the human is alerted |
| Container images | third-party inputs pinned by digest, refreshed monthly, with a rollback reference |
| Backups | provider backups on + app-level database dumps stored off the server |
| Memory | swap + low swappiness, earlyoom protecting sshd/tailscaled/cloudflared, limits on spiky containers |
| Alerts | disk, pending reboot, OOM kills, backup failure, tunnel down: pushed to the human |

---

## 2. Tailscale (the new front door)

**Goal:** the server is reachable over the tailnet before anything else is closed.

**ASK** the human for: a Tailscale auth key (admin console -> Settings -> Keys ->
Generate auth key). For a server, recommend a **one-off, tagged, pre-approved
auth key** with a tag such as `tag:server`; leave the device's **Ephemeral**
option off. These are separate choices: one-off controls key reuse, while
Ephemeral controls whether the enrolled device disappears when it goes offline.
Tagged devices do not expire by default, so the server
does not drop off the tailnet after 180 days. The tag must exist in the tailnet
policy file (`tagOwners`) first. If the human prefers no tags, use a plain key
and ask them to **disable key expiry** for this machine in the admin console
afterwards.

Store the key in `/root/ts-authkey` with mode 600 without pasting it into shell
history or chat. The CLI receives the key briefly while enrolling, so use a
one-off key and run this only from a trusted root session:

```bash
curl -fsSL https://tailscale.com/install.sh | sh        # adds the Tailscale apt repo
sudo sh -c 'TS_AUTH_KEY=$(cat /root/ts-authkey); export TS_AUTH_KEY; tailscale up --auth-key="$TS_AUTH_KEY" --advertise-tags=tag:server; unset TS_AUTH_KEY'
sudo rm -f /root/ts-authkey                              # deletion is not a substitute for revocation
tailscale ip -4                                          # note the 100.x address
```

If the key was reusable or may have been exposed, **ASK** the human to revoke it
in the admin console after enrollment.

**Check:** from the human's laptop (on the same tailnet):
`ssh <user>@<100.x address>` works. Do not continue until this is true.

**Note:** ordinary `sshd` over the tailnet is enough. Tailscale SSH (`--ssh`) is
an option that replaces SSH keys with tailnet identity; only enable it if the
human wants that model.

**ASK** the human to turn on **Device Approval** (admin console -> Settings ->
Device management -> "Manually approve new devices"). Without it, anyone who
gets hold of a login or an auth key can add a device to the tailnet and is then
"inside", next to the servers. With it, every new device waits for an admin.
Approve this server right after it joins. **Tailnet Lock** (same page) goes
further: new devices must be signed by a trusted device, so even a compromised
Tailscale coordination server cannot add one. It needs signing keys on two or
more of the human's devices and careful key handling; suggest it, do not enable
it yourself.

**Restrict the tailnet policy.** The default policy lets every device reach
every other device, so a compromised server can reach the human's laptop and
phone (dev servers, file shares, anything listening). That is wrong even for one
person: a server is the device most likely to be compromised first (public
services, AI agents, dependencies), and it must never be able to start
connections to the human's own devices.

Before changing the policy, check on every server:

- `tailscale debug prefs | grep RunSSH`: if `true`, the server uses Tailscale
  SSH, which follows the policy's `ssh` block. The default `ssh` block targets
  `autogroup:self` and does not match tagged devices, so add an `ssh` rule for
  `tag:server` first or keep using ordinary `sshd`.
- `tailscale funnel status`: the default Funnel attribute in `nodeAttrs` targets
  `autogroup:member`, so a tagged server loses Funnel. Extend that attribute to
  `tag:server` if Funnel is in use.
- List every server-to-server connection the setup needs (backups, monitoring,
  SSH between servers). Allow exactly those, nothing more.
- A server that joined **without** a tag: tag it first (Machines -> Edit ACL
  tags). Tagging through the API (`POST /device/{id}/tags`) leaves key expiry
  on; turn it off separately (`POST /device/{id}/key` with
  `{"keyExpiryDisabled": true}`), or the server drops off after 180 days.

Then **ASK** the human to replace the default `grants` entry (admin console ->
Access controls -> JSON editor) with the smallest explicit operator group. Do
not use `autogroup:member` in an organisation: it includes every tailnet member,
not just the server operators.

```jsonc
"tagOwners": {
  "tag:server": ["autogroup:admin"],
},
"groups": {
  "group:operators": ["<human email>"],
},
"grants": [
  // Only named operators may initiate connections to servers.
  { "src": ["group:operators"], "dst": ["tag:server"], "ip": ["*"] },
  // Servers may only reach each other, and only on SSH.
  // Drop this rule if there is only one server.
  { "src": ["tag:server"], "dst": ["tag:server"], "ip": ["tcp:22"] },
],
"tests": [
  { "src": "tag:server", "accept": ["tag:server:22"],
    "deny": ["<human email>:22", "tag:server:443"] },
  { "src": "<human email>", "accept": ["tag:server:22"] },
],
```

Leave the existing `ssh` and `nodeAttrs` blocks as they are, apart from the
changes the checks above call for. The `tests` block makes the admin console
refuse a policy that would break these rules later.

**Check:** from the server, a connection to a port that is open on the laptop
must fail: `nc -zv -w3 <laptop 100.x> <port>`. From the laptop,
`ssh <user>@<server>` must still work.

**Rollback:** `sudo tailscale down` (public SSH still works at this point).

---

## 3. Host firewall (ufw)

**Goal:** default deny inbound; SSH only on the tailnet interface.

Run this **from a session that is itself over Tailscale**, with the dead-man
switch armed:

```bash
sudo systemd-run --unit=deadman --on-active=5m /usr/sbin/ufw disable
sudo apt-get install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0 to any port 22 proto tcp comment 'SSH over Tailscale'
sudo ufw allow 41641/udp comment 'Tailscale direct connections'
sudo ufw --force enable
```

Open a **new** SSH session over the tailnet. If it works:
`sudo systemctl stop deadman.timer`.

Do **not** add `80/tcp` or `443/tcp` rules. Web traffic will come in through the
tunnel (Phase 5), which needs no inbound port.

**Check:** `sudo ufw status verbose` shows the rules above plus only documented,
intentional exceptions (for example Mosh on `tailscale0`).

**Rollback:** `sudo ufw disable`.

---

## 4. SSH hardening

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf >/dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AllowUsers <admin-user>
X11Forwarding no
MaxAuthTries 3
EOF
sudo sshd -t && sudo systemctl reload ssh
```

**ASK** the human which user(s) log in; `AllowUsers` lists exactly those. This
is the default: root cannot log in at all, and any other account (an app user,
a forgotten test user) is refused even if it has a key. Before you reload,
confirm that user has a working key and sudo in a second session. Only if no
non-root sudo user exists yet: use `PermitRootLogin prohibit-password`, drop the
`AllowUsers` line, and create that user first. Do not change `ListenAddress` or `Port`: on Ubuntu 24.04+ SSH is
socket-activated, and the firewall already limits it to the tailnet. Open a new
session to confirm before closing the current one.

`fail2ban` becomes nearly irrelevant once SSH is not public; keep it if it is
already there, do not add it just for this.

Why no custom SSH port (2222 etc.)? A non-standard port only hides a door that
is still open: it cuts log noise from bots that scan port 22, but a full port
scan finds it in seconds. Here SSH is not reachable from the internet at all
(ufw allows it only on `tailscale0`, the cloud firewall only lets Tailscale in),
so there is no door to hide and a custom port adds nothing but friction. A
custom port plus fail2ban is the right fallback only for a server that cannot
use Tailscale.

---

## 5. Cloudflare Tunnel (the only way in for websites)

**Goal:** every public hostname is served by `cloudflared`, which dials *out* to
Cloudflare. Nothing listens on a public port. Cloudflare's WAF and DDoS
protection sit in front.

Assume the server's IP is known. Bots scan the whole IPv4 space in minutes,
the provider's address blocks are public, and old DNS records and certificate
transparency logs leak it too. The protection is not that the server is hidden;
it is that nothing on it answers. What the tunnel does not change: every
request to a public site still reaches the app, so a weak app is still weak
(9.6), and Cloudflare sees the traffic it passes on. Tailscale stays as a
separate path for the human, so the server can still be reached and fixed when
the tunnel or Cloudflare is down.

**ASK** the human: which domains, and is each domain's DNS on Cloudflare? A
tunnel only works for a zone whose nameservers are Cloudflare's. If a domain's
DNS is elsewhere (GoDaddy, Namecheap...), the human must move the nameservers to
Cloudflare first (free plan is fine).

### 5.1 Install cloudflared from the apt repo (not as a loose binary)

A binary dropped in `/usr/local/bin` never gets updated. Use the repo:

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' \
  | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt-get update && sudo apt-get install -y cloudflared
```

### 5.2 Create the tunnel

**Option A (recommended for a new setup): remotely managed.** **ASK** the human
to create the tunnel in the Cloudflare dashboard (Zero Trust -> Networks ->
Tunnels -> Create a tunnel -> Cloudflared) and give you the token. Then:

```bash
sudo cloudflared service install "$(sudo cat /root/cf-tunnel-token)" && sudo rm -f /root/cf-tunnel-token
```

Current `cloudflared service install` writes the runtime token to a token file
and configures the service with `--token-file`. Verify that instead of assuming:

```bash
sudo systemctl cat cloudflared | grep -- --token-file
sudo find /etc/cloudflared -maxdepth 1 -type f -name '*token*' -printf '%m %u:%g %p\n'
```

The token file must be root-owned and mode 600. If this version embeds the token
directly in a world-readable unit, do not continue: use a root-only token file
and `cloudflared tunnel run --token-file <path>` instead. A tunnel token lets
anyone run a connector for that tunnel; rotate it if exposed.

Public hostnames are then added in the dashboard (or via the API): hostname ->
`http://localhost:<port>`. The dashboard also creates the DNS record.

**Option B: locally managed** (config file on the server, good when an agent
manages routes): run `cloudflared tunnel login` and
`cloudflared tunnel create <name>` on the **operator's trusted computer**, then
copy only the tunnel-specific `<TUNNEL_ID>.json` to the server as root mode 600.
Do not leave `cert.pem` on a shared VPS: it is a broader account/zone credential
than the connector JSON. Use this ingress list in `/etc/cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL_ID>
credentials-file: /etc/cloudflared/<TUNNEL_ID>.json
ingress:
  - hostname: app.example.com
    service: http://localhost:3000
  - service: http_status:404        # must be last
```

```bash
sudo cloudflared tunnel --config /etc/cloudflared/config.yml ingress validate
sudo cloudflared tunnel --config /etc/cloudflared/config.yml ingress rule https://app.example.com/
sudo systemctl restart cloudflared
```

**Gotcha:** `cloudflared tunnel route dns` uses the `cert.pem` from `tunnel login`,
which is bound to **one zone**. For a hostname in another zone it does not fail:
it silently creates `app.otherzone.com.firstzone.com`. For other zones, set the
DNS record via the Cloudflare API, the dashboard, or the Cloudflare MCP server,
and delete any such stray record.

### 5.3 DNS: a proxied CNAME, never an A record

For each hostname the record must be:
`CNAME <host> -> <TUNNEL_ID>.cfargotunnel.com`, **proxied** (orange cloud).

A *proxied A record to the server IP* is not good enough: Cloudflare still
connects to the origin on 80/443, so those ports stay open. Find them:
records of type A/AAAA whose content is the server's IP.

### 5.4 Migrating a live site with zero downtime

1. Add the ingress rule and restart `cloudflared` (old path still works).
2. Compare responses: `curl -H "Host: <host>" http://127.0.0.1:<port>/` on the
   server vs. through the old path. Same status codes on `/`, a health URL, and
   any webhook endpoint.
3. Switch the DNS record to the tunnel CNAME (proxied). Test again from outside.
4. Watch for direct traffic before closing the old path:
   `sudo timeout 240 tcpdump -nn -i eth0 'tcp[tcpflags] & tcp-syn != 0 and (dst port 80 or dst port 443)'`.
   Bare SYNs from random addresses are scanners. Real clients (webhooks from
   Meta, Stripe, etc.) that still use the old IP show up as repeated full
   connections; wait out their DNS TTL.
5. Stop whatever listened publicly (a reverse proxy container, nginx on
   `0.0.0.0:443`), remove any `80`/`443` ufw rules.

**Rollback:** restore the old A record, `ufw allow 80/tcp`, `ufw allow 443/tcp`,
start the old proxy.

### 5.5 Zone settings (once per Cloudflare zone)

**ASK** the human to set these in the Cloudflare dashboard (SSL/TLS -> Edge
Certificates), or to approve a token that may:

- **Always Use HTTPS:** on.
- **Minimum TLS version:** 1.2.
- **HSTS:** on, `max-age` 6 months. `includeSubDomains` only if every
  subdomain serves HTTPS. **No preload:** it is very hard to undo.

**Check:** `curl -sI http://<host>` returns a 301 to `https://`;
`curl -sI https://<host> | grep -i strict-transport` prints the header.

### 5.6 Decommissioning: removing is not stopping

When an app goes away, remove every layer, in this order:

1. The app (container or service, and files no longer needed).
2. Its tunnel ingress rule.
3. Its DNS record (**ASK**, or via whoever manages DNS).
4. Its secrets and tokens: revoke them at the provider, do not only delete the
   file.

Then:

- Check which config the service **actually loads** (`systemctl cat cloudflared`,
  `ps -o args -C cloudflared`). An old copy of a config file can be the one in
  use and silently undo your edit.
- Apps on external platforms (PaaS, serverless, scale-to-zero hosts): stopping
  or scaling to zero is not removing. Many start again on the next request and
  keep serving or billing. Delete the app and its DNS record.
- Every quarter: list every public hostname with an owner and a purpose.
  Anything without both goes.

---

## 6. Cloud firewall (Hetzner): the second lock

**Goal:** even if something on the server opens a port by mistake, the provider
drops the traffic before it reaches the server.

Allow **UDP 41641** from anywhere so Tailscale can make direct connections, and
allow **ICMP** for path-MTU discovery and diagnostics. ICMP is not an
application port; blocking it adds little security and makes network failures
harder to diagnose. Without UDP 41641 everything still works, but Tailscale
falls back to relays (DERP) and SSH gets noticeably slower. No outbound rules,
which in Hetzner means all outbound is allowed (needed for Tailscale, the
tunnel, updates, APIs).

Run the `hcloud` CLI on the **operator's computer**, not on a shared VPS.
**ASK** for a narrowly scoped project token with read/write, keep it in
`~/.config/hcloud/cli.toml` mode 600, and remove or revoke it after use:

```bash
hcloud firewall create --name tailscale-only
hcloud firewall add-rule tailscale-only --direction in --protocol udp --port 41641 \
  --source-ips 0.0.0.0/0 --source-ips ::/0 --description "Tailscale direct"
hcloud firewall add-rule tailscale-only --direction in --protocol icmp \
  --source-ips 0.0.0.0/0 --source-ips ::/0 --description "ICMP diagnostics"
hcloud firewall apply-to-resource tailscale-only --type server --server <SERVER_NAME>
```

Or **ASK** the human to do it in the Console: Firewalls -> Create Firewall ->
remove the default SSH rule -> add UDP 41641 and ICMP from Any IPv4 + Any IPv6
-> Apply to: the server(s).

**Check:** `tailscale ping <server>` from the laptop says `via <ip>:41641`
(direct), SSH works, the sites work, an external `nmap` finds nothing open.

**Rollback:** detach the firewall from the server in the Console, or
`hcloud firewall remove-from-resource tailscale-only --type server --server <SERVER_NAME>`.

---

## 7. Docker rules

Docker's published ports **bypass ufw**: Docker inserts its own NAT rules before
ufw's. `ports: ["8080:80"]` is open to the internet even when `ufw status` says
deny. The cloud firewall (Phase 6) catches this, but do not rely on it alone.

- Publish as `127.0.0.1:8080:80`, never `8080:80` or `<public-ip>:80:80`.
  If only another container needs the port, do not publish it at all.
- Find offenders: `docker ps --format '{{.Names}} {{.Ports}}' | grep -- '->' | grep -vE '127\.0\.0\.1:|\[::1\]:'`.
- A container using `network_mode: host` has no published-port line. Audit it
  separately with `docker inspect -f '{{.Name}} {{.HostConfig.NetworkMode}}'`
  and verify every socket it creates with `ss -tulpn`.
- Log rotation and live-restore (containers keep running while the Docker daemon
  is upgraded or restarted):

  ```bash
  sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
  {
    "log-driver": "json-file",
    "log-opts": { "max-size": "10m", "max-file": "3" },
    "live-restore": true
  }
  EOF
  sudo systemctl reload docker
  ```

  (Merge with an existing `daemon.json` instead of overwriting it.)
- Pin third-party images by digest (`image:tag@sha256:...`), not only by tag.
  Tags can move; a digest cannot. Record the previous digest as the rollback.
  Locally built images may use a release tag plus the source commit instead.
- Weekly cleanup: `docker image prune -f` and
  `docker builder prune -f --filter until=168h`. **Never** put
  `docker system prune -a --volumes` in a scheduled job: it deletes named
  volumes, with their data.
- Every long-running container: `restart: unless-stopped`. A container you stop on
  purpose then stays stopped across reboots.
- One app per directory: `/opt/apps/<app>/{docker-compose.yml,.env,README.md}`,
  `.env` mode 600, never in git.

---

## 8. Updates: the part that silently decays

Servers rarely get hacked through the thing you configured carefully. They get
hacked through the package nobody updated. Treat updates as four separate
streams, because each one is updated by a different mechanism and each one
fails silently in its own way.

| Stream | Mechanism | Silent failure mode |
| --- | --- | --- |
| Ubuntu security updates | `unattended-upgrades`, daily | Kernel and libc updates need a reboot nobody does |
| Third-party apt repos (Docker, Tailscale, cloudflared) | **not** covered by default | Months behind; a loose binary never updates at all |
| Container images | nothing, unless you pull | `:latest` images that were last pulled a year ago |
| Your app's dependencies | your deploy process | Out of scope here; flag to the human |

### 8.1 Ubuntu security updates

```bash
sudo apt-get install -y unattended-upgrades
sudo dpkg-reconfigure -f noninteractive unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades    # both values must be "1"
```

Check it actually runs: `tail /var/log/unattended-upgrades/unattended-upgrades.log`.

On Ubuntu, **Ubuntu Pro** adds Livepatch (kernel security fixes without reboot)
and ESM security updates. It is free for personal use on a small number of
machines; commercial use needs a subscription. **ASK** whether the human wants
it. If yes:

1. **ASK** for the token (ubuntu.com/pro). Keep it out of shell history and
   files: `read -rs T && sudo pro attach "$T"; unset T`.
2. `sudo pro enable livepatch` (and `esm-apps` if it is not on yet).
3. **Check:** `pro status` lists `esm-infra`, `esm-apps` and `livepatch` as
   enabled.

### 8.2 Third-party repos

Find the origin of each repo:
`grep -H '^Origin:' /var/lib/apt/lists/*InRelease | grep -iE 'docker|tailscale|cloudflare'`
(on a standard setup: `Docker`, `Tailscale`, `cloudflared`).

Low-risk, self-contained tools (Tailscale, cloudflared) can be added to
unattended-upgrades with an origins pattern, using the `o=` value shown:

```bash
sudo tee /etc/apt/apt.conf.d/52unattended-third-party >/dev/null <<'EOF'
Unattended-Upgrade::Origins-Pattern {
        "origin=Tailscale";
        "origin=cloudflared";
};
EOF
sudo unattended-upgrade --dry-run --debug 2>&1 | grep -iE "allowed origins|tailscale|cloudflared"
```

Adjust the `origin=` strings to what that grep printed; the dry run must
list them as allowed. Match on `origin=` only. Do not add `codename=` or
`suite=`: the cloudflared repo publishes under suite `any`, so a pattern that
also matches on the release codename silently skips it while Tailscale still
updates. Docker Engine restarts the daemon on upgrade: keep it in
the monthly window (8.4) unless `live-restore` is on and the human agrees.

### 8.3 Reboots

`/var/run/reboot-required` appears after kernel/libc updates. Pick one policy
with the human:

- **Stateless server** (only containers, nothing interactive): automatic reboot
  at a quiet hour.

  ```bash
  sudo tee /etc/apt/apt.conf.d/53unattended-reboot >/dev/null <<'EOF'
  Unattended-Upgrade::Automatic-Reboot "true";
  Unattended-Upgrade::Automatic-Reboot-Time "04:00";
  EOF
  ```

- **Server with interactive work** (agent sessions, tmux, long jobs): no automatic
  reboot, but an **alert** when a reboot has been pending for more than 7 days,
  and a reboot in the monthly window. Before rebooting, check for jobs that are
  running (cron one-shots, imports) and pick a time between them.

- **Automatic reboot plus a post-boot report** (what the author runs on two
  servers with agent sessions): only works if everything comes back on its own:
  containers with a restart policy, and agent/tmux sessions started by systemd
  units. Updates install daily; the server reboots at 02:00 only when an update
  asks for it (no `reboot-required`, no reboot), even with users logged in.

  ```bash
  sudo tee /etc/apt/apt.conf.d/60auto-reboot >/dev/null <<'EOF'
  Unattended-Upgrade::Automatic-Reboot "true";
  Unattended-Upgrade::Automatic-Reboot-WithUsers "true";
  Unattended-Upgrade::Automatic-Reboot-Time "02:00";
  EOF
  ```

  Then a oneshot systemd unit that runs 5 minutes after each boot and sends the
  human one message: host, kernel, containers that are not running or are
  unhealthy, failed systemd units, and whether the agent sessions are back. A
  reboot nobody hears about is fine; a reboot that left something down must
  reach the human. Why: before this, kernel and libc updates sat for 25–37 days
  with a reboot pending and no alert.

### 8.4 Monthly maintenance window (checklist)

Run this once a month, with the human's go-ahead, at a quiet time:

1. Audit (Phase 1) and save the output.
2. Save a baseline to compare after the reboot:
   `docker ps --format '{{.Names}}' | sort > /root/pre-maint-containers.txt` and
   `systemctl list-units --type=service --state=running --no-legend | awk '{print $1}' | sort > /root/pre-maint-services.txt`.
3. `sudo apt-get update && sudo DEBIAN_FRONTEND=noninteractive apt-get -y -o Dpkg::Options::=--force-confold upgrade`.
   Packages still listed as upgradable afterwards are usually Ubuntu *phased*
   updates; leave them.
4. Container images, per app: tag the current image as rollback, pull, recreate,
   check health.

   ```bash
   cd /opt/apps/<app>
   docker tag <image>:<tag> <image>:rollback-$(date +%Y%m%d)
   docker compose pull && docker compose up -d
   ```

   For third-party images, record and deploy the reviewed digest
   (`postgres:16.4@sha256:...`, not `postgres:latest`) and bump it deliberately;
   never auto-update databases. A version tag is useful context, but only the
   digest is immutable.
5. Reboot if required; afterwards diff against the baseline with `comm -23`.
   Anything missing must be explained (a one-off job is fine, a failed service
   is not).
6. External scan (Phase 10). Log what changed.
7. Tailscale admin console -> Machines: remove devices with an expired key or
   that nobody recognises.

### 8.5 Patch-status alert

Install a small weekly check that pushes to the human. Any notification
channel works (Telegram bot, ntfy, email); **ASK** which one. The check:

```bash
#!/bin/sh
# /usr/local/sbin/patch-status : prints a one-line warning, or nothing if all is well
pending_list=$(apt list --upgradable 2>/dev/null | tail -n +2)
pending=$(printf '%s\n' "$pending_list" | sed '/^$/d' | wc -l)
security=$(apt-get -s upgrade 2>/dev/null | awk '/^Inst / && /-security/ {n++} END {print n+0}')
critical_tools=$(printf '%s\n' "$pending_list" | grep -Ec '^(docker-ce|docker-ce-cli|containerd\.io|tailscale|cloudflared)/')
reboot=""; if [ -f /var/run/reboot-required ]; then
  age=$(( ( $(date +%s) - $(stat -c %Y /var/run/reboot-required) ) / 86400 ))
  [ "$age" -ge 7 ] && reboot="reboot pending ${age}d"
fi
old=0
now=$(date +%s)
for id in $(docker image ls -q 2>/dev/null | sort -u); do
  created=$(docker image inspect -f '{{.Created}}' "$id" 2>/dev/null) || continue
  epoch=$(date -d "$created" +%s 2>/dev/null) || continue
  [ $((now - epoch)) -ge 15552000 ] && old=$((old + 1))  # 180 days
done
msg=""
[ "$security" -gt 0 ] && msg="$msg $security security updates pending;"
[ "$critical_tools" -gt 0 ] && msg="$msg $critical_tools infrastructure packages pending;"
[ "$pending" -gt 20 ] && msg="$msg $pending total updates pending;"
[ -n "$reboot" ] && msg="$msg $reboot;"
[ "$old" -gt 0 ] && msg="$msg $old images older than 6 months;"
[ -n "$msg" ] && echo "$(hostname):$msg"
```

Run it weekly from cron and send its output (if any) to the notification channel.
Test the delivery once with a forced warning; a script that prints a warning but
never reaches the human is not an alert.

---

## 9. Backups, monitoring, and multi-agent hygiene

### 9.1 Backups (two layers)

- **Provider backups** (Hetzner: +20 % of the server price, daily, 7 kept). They
  snapshot a running disk, so a database on it may be mid-write.
- **App-level dumps** for every database, consistent by design, copied *off* the
  server (object storage or another host). Writing a file to `/opt/backups` is
  only the first half of a backup; the same disk can still destroy both copies.
- A manual **snapshot** before risky operations: power the server off first so
  databases are consistent. Delete it afterwards (it costs per GB per month).
- Follow 3-2-1: three copies, two kinds of storage, one off-site. Off-site can
  be a Hetzner Storage Box or Backblaze B2 via `rclone`; encrypt it
  (`rclone crypt`) because the dumps contain user data.
- Test a restore at least once a quarter. A backup that was never restored is
  a hope.

Example PostgreSQL flow with a root-only `rclone crypt` remote named
`offsite-crypt`:

```bash
sudo bash -euo pipefail -c '
umask 077
stamp=$(date -u +%Y%m%dT%H%M%SZ)
dir=/var/backups/apps/<app>
file=$dir/<app>-$stamp.sql.gz
mkdir -p "$dir"
cd /opt/apps/<app>
docker compose exec -T db pg_dump -U <user> <db> | gzip -9 >"$file"
test -s "$file"
gzip -t "$file"
sha256sum "$file" >"$file.sha256"
rclone copyto "$file" "offsite-crypt:<app>/$(basename "$file")"
rclone copyto "$file.sha256" "offsite-crypt:<app>/$(basename "$file.sha256")"
rclone size "offsite-crypt:<app>" >/dev/null
find "$dir" -type f -mtime +14 -delete
'
```

Adapt the dump command for MongoDB or SQLite, but keep the same gates: non-empty,
format validation, checksum, encrypted off-server copy, retention, failure
alert, and a documented restore test. Keep the `rclone` configuration root-only.

### 9.2 Alerts worth having

- Disk usage above 85 % (and auto-clean known caches: package caches, browser
  profiles in `/tmp`, old images with `docker image prune`).
- Pending reboot older than 7 days, update backlog (8.5).
- Backup job failed or produced an empty file.
- Tunnel down: `systemctl is-active cloudflared`, plus an external HTTP check of
  one site.
- journald capped so logs cannot fill the disk:
  `/etc/systemd/journald.conf.d/retention.conf` with `SystemMaxUse=1G` and
  `MaxRetentionSec=30day`.
- Any kernel OOM kill or earlyoom action (9.3).
- Apps that write their own log files: a logrotate rule in
  `/etc/logrotate.d/<app>` (`weekly`, `rotate 4`, `compress`, `missingok`,
  `copytruncate`). journald limits do not cover these.
- App data that only grows (uploads, snapshots, caches, exports): a cleanup job
  with a fixed age, or a size alert.

### 9.3 Memory and the OOM killer

On a small server, running out of memory is the most common outage, and the
default Linux behaviour is the worst one: the system thrashes for minutes, then
the kernel OOM killer picks a large process, which may be your database, the
tunnel, or Tailscale (your only way in). Set up four things:

1. **Swap as a buffer, not as memory.** A 2 GB swap file plus low swappiness:
   a spike slows things down instead of killing them, and idle processes are
   paged out only under real pressure.

   ```bash
   sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
   sudo mkswap /swapfile && sudo swapon /swapfile
   echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
   echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf && sudo sysctl --system
   ```

2. **earlyoom**, which acts before the kernel does (default: SIGTERM at 10 %
   free RAM and swap, SIGKILL at 5 %), and never picks your lifelines:

   ```bash
   sudo apt-get install -y earlyoom
   echo 'EARLYOOM_ARGS="-r 3600 --avoid (^|/)(sshd|tailscaled|cloudflared|dockerd|containerd|systemd|postgres|mongod)$ --prefer (^|/)(chrome|chromium|headless_shell)$"' \
     | sudo tee /etc/default/earlyoom
   sudo systemctl enable --now earlyoom && sudo systemctl restart earlyoom
   ```

   Adjust `--prefer` to whatever is expendable on this server (browsers,
   build jobs, batch workers).

3. **A memory limit on everything that can spike.** Builds, headless browsers,
   ML or routing engines, imports. In Compose:

   ```yaml
   services:
     worker:
       mem_limit: 1g          # hard ceiling: this container is killed, not the host
       mem_reservation: 256m
   ```

   For systemd services and agent sessions: `MemoryMax=1G` (and `MemoryHigh=`
   for a soft brake) in the unit or a drop-in. Measure the peak first
   (`docker stats`, `systemctl status`) and set the limit just above it.

4. **Know when it happened.** Count kernel OOM kills and earlyoom actions and
   alert on any:

   ```bash
   journalctl -k --since "-24h" | grep -ciE "out of memory|oom-kill"
   journalctl -u earlyoom --since "-24h" | grep -ci "sending SIG"
   ```

Headless Chrome deserves a special mention: agents start it for scraping and
screenshots and often leave it running, each instance holding hundreds of MB,
with profile directories piling up in `/tmp`. Always pass `--user-data-dir` to
a temp directory, close the browser, and delete the directory afterwards.

Measured reference points (real servers, 2026): an idle Claude Code session
holds ~300 MB; a dozen small web containers (Node, Python, Umami + Postgres,
MongoDB) fit in ~2 GB; a routing-tile build peaked at 4.3 GB.

### 9.4 When several agents share one server

- Agents running as the same Linux user can read each other's secrets, whatever
  the per-project config says. Give each project that holds a sensitive
  credential its own Linux user, or keep the credential off the server.
- Broad credentials (a Cloudflare token for all zones, a cloud API token with
  write access) belong on the human's own machine, via OAuth where possible, not
  on a shared server.
- Every agent logs its changes to the same change log, and reads it before
  starting.
- An agent that loops (same failing step, again and again) should stop after
  three failed approaches and ask.
- Code an agent generates and runs (scrapers, one-off scripts, untrusted repos)
  belongs in a throwaway container, not on the host:
  `docker run --rm --network none --cap-drop ALL --read-only --memory 512m --cpus 0.5 --pids-limit 128 -v "$PWD":/work:ro <image> ...`.
  Give it network only when the task needs it, and never mount the agent's own
  config or credential directories into it.
- **Passwordless sudo for the agent user is a decision, not a default.** It
  makes the agent root-equivalent: whatever compromises the agent compromises
  the server. **ASK**; if the human keeps it, record it as an accepted risk.
  Otherwise limit sudo to the exact commands needed in
  `/etc/sudoers.d/<agent>` (check with `sudo visudo -c`).
- Agent admin UIs and gateways bind to `127.0.0.1` and are reached over
  `tailscale serve` (tailnet-only HTTPS). Never `tailscale funnel` or the tunnel
  for anything that can run commands.

---

### 9.5 Anti-patterns: check for these explicitly

Each of these looks fine at a glance and is wrong. Run the check; if it hits,
fix it in the phase named.

| Anti-pattern | Why it is wrong | Check | Fix |
|---|---|---|---|
| Old reverse proxy (Caddy, nginx, Traefik) still on 80/443 next to the tunnel | Every site is reachable by IP, bypassing Cloudflare | `ss -tlnp \| grep -E ':(80\|443) '` | Stop it or bind to 127.0.0.1 (Phase 5.4) |
| Docker port published as `8080:80` | Docker writes its own iptables rules; ufw shows it closed while it is open | `docker ps --format '{{.Ports}}' \| grep -v 127.0.0.1` | `127.0.0.1:8080:80` (Phase 7) |
| cloudflared as a loose binary in `/usr/local/bin` | Never updates; months behind on fixes | `dpkg -S $(readlink -f $(which cloudflared))` errors | apt repo (Phase 5.1) |
| `cloudflared tunnel route dns` for a domain the cert is not bound to | Silently creates `<host>.<other-zone>` junk records instead of the intended one | Inspect DNS of the cert's zone after each run | Create the CNAME via the Cloudflare API/dashboard (Phase 5.3) |
| A record pointing at the server IP | Leaks the origin; the IP stays useful to attackers after you close it | `dig +short <host>` shows the server IP | Proxied CNAME to the tunnel (Phase 5.3) |
| Only Ubuntu in unattended-upgrades | Tailscale, cloudflared, Docker lag for months | `apt list --upgradable` lists them | Origins-Pattern (Phase 8.2) |
| `reboot-required` ignored | Kernel and libc fixes are not active until reboot | `ls -l /var/run/reboot-required` older than 7 days | Reboot in the window (Phase 8.3) |
| Default tailnet policy ("everyone reaches everything") | A compromised server can reach the human's laptop and phone | From the server: `nc -zv -w3 <laptop 100.x> <open port>` succeeds | Restrictive `grants` + `tests` (Phase 2) |
| Tunnel or tailnet as the *only* lock | One misconfigured container re-opens the host | Cloud firewall missing | Phase 6 |
| Treating the tunnel as app security | Cloudflare forwards every request; a weak login or an open admin page is still reachable | Run the 9.6 table | Fix the app (9.6) |
| Tokens in files other agents or logs can read | Any agent session or log shipper can exfiltrate them | List candidate **filenames only**: `rg -l -i '(token\|secret\|api[_-]?key)' <workspaces>`; never print matching lines. Prefer `gitleaks detect --redact` where available | Root-only file, mode 600, rotate if exposed (Rule 4) |
| Zone without Always Use HTTPS / HSTS | Logins and cookies can travel over plain HTTP | `curl -sI http://<host>` does not redirect | 5.5 |
| DNS record or tunnel rule for an app that is gone | Subdomain takeover, or an old service still answering | List DNS records and ingress rules; compare with running apps | 5.6 |
| Public admin UI with only the app's login | Every bot on the internet gets to try passwords | `curl -sI https://<admin-host>` returns the app, not Access | 9.7, or tailnet-only (9.4) |
| App service running as root | One app bug is the whole server | `systemctl show -p User <unit>` is empty or `root` | 9.8 |
| `docker system prune -a --volumes` in cron | Deletes data volumes | `grep -r prune /etc/cron* /var/spool/cron /etc/systemd/system` | 7 |
| Source maps served in production | Full source readable by anyone | `curl -s -o /dev/null -w '%{http_code}' https://<host>/<bundle>.js.map` returns 200 | 9.6 |

### 9.6 The apps behind the tunnel

Phases 2-8 close the doors. They do nothing for a public app with a bad lock:
Cloudflare passes every visitor through to it. On a server we audited after
hardening, the host layer was clean, and every critical and high finding was in
application code. Check each public app for these, and report what you find to
the human; fixing app code is usually the app owner's call (**ASK**).

| Check | What went wrong | How to look | Fix |
|---|---|---|---|
| Framework versions with known vulnerabilities | An old Next.js with a remote-code bug in its image optimizer | `npm audit --omit=dev`, `pip-audit`, or the framework's security advisories against the version in the lockfile | Update; rebuild the image (Phase 8.4) |
| Logins without a limit on attempts | 6-digit login codes with unlimited tries: brute-forceable in hours | Read the login and code-verify handlers; try 20 wrong codes against a test account | Rate limit per account and per IP; expire codes after a few tries |
| Endpoints that spend money without a login | Public routes that call a paid AI API, so anyone can run up the bill | List routes that call paid APIs; `curl` each without a session | Require a login, add a per-user quota, set a spending cap at the provider |
| Admin pages that became public again | An admin page behind a login was exposed again after a later change | `curl -s -o /dev/null -w '%{http_code}' https://<host>/admin` (and the app's real admin paths) from outside: must be 401/403/404 or a login redirect | Keep admin UIs tailnet-only (9.4) or behind Cloudflare Access |
| Webhooks without a shared secret | A messaging webhook accepted unauthenticated posts from anyone | `curl -X POST` a fake payload to the webhook URL: must be rejected | Verify the provider's signature or a shared secret header |
| Apps running as root or as the agent's user | One app bug gives access to every other app and every agent credential | `ps -o user,cmd -C node,python3,gunicorn`; `docker inspect -f '{{.Config.User}}' <ctr>` | A restricted user per app; non-root containers |
| OAuth callback without a proper `state` | Login CSRF: an attacker links their account to the victim's session | Read the OAuth start and callback handlers | Random, single-use `state` bound to the session and checked on the callback |
| Source maps, stack traces or secrets in what the browser gets | Source code, internals or API keys readable by anyone | `curl` a `.js.map`; trigger an error; search the built JS for key prefixes | No source maps or stack traces in production; secrets server-side only |
| CORS `*` on endpoints with cookies or writes | Any site can call them in the user's name | `curl -sI -H 'Origin: https://example.org' https://<host>/<api>` | An explicit list of allowed origins |
| Endpoints that change data without a login | Anyone can write or delete | `curl -X POST` (and PUT/DELETE) without a session | Require authentication on every write |

Re-run this table whenever an app changes, not only at hardening time.

### 9.7 Private apps (only known users)

The default above assumes a public website. For an internal tool or a client
app with a closed list of users, do not rely on the app's own login alone:

- Put a **Cloudflare Access** application in front of the hostname (Zero Trust
  -> Access -> Applications -> self-hosted, or "Protect with Access" on the
  tunnel's public hostname). Policy: allow an explicit list of e-mail addresses
  or one identity provider group; no "everyone" rule. **ASK** the human for the
  list; never add addresses yourself.
- One-time PIN or the identity provider as login method; session 24 hours or
  shorter.
- Keep the app's own login as the second layer: Access does not replace it.
- The same applies to an admin UI that must be public because a client or a
  phone without Tailscale needs it; otherwise keep admin UIs tailnet-only (9.4).
- Check from outside: `curl -s -o /dev/null -w '%{http_code}' https://<host>/`
  must return a redirect to `cloudflareaccess.com` (302) or 403, not the app.
- Webhooks from a provider cannot pass Access: give them their own path or
  hostname with a service-token or bypass policy for that exact path only, never
  the whole host, and verify the provider's signature (9.6). The same goes for a
  public tracking script or health check.

### 9.8 Without Docker: systemd services

Docker is the default in this playbook, not a requirement. A small app can run
as a systemd service instead:

- One system user per app (`sudo useradd --system --home /opt/apps/<app>
  --shell /usr/sbin/nologin <app>`), owning only its own directory. Never run it
  as root or as the agent's user.
- Bind to `127.0.0.1:<port>`; cloudflared points there (Phase 5).
- In the unit: `User=<app>`, `Restart=on-failure`, `MemoryMax=` (9.3),
  `NoNewPrivileges=yes`, `ProtectSystem=strict`, `ReadWritePaths=` for its data,
  `PrivateTmp=yes`, `ProtectHome=yes`, `CapabilityBoundingSet=` (empty), and
  `InaccessiblePaths=` for other apps' and agents' directories. Secrets via
  `EnvironmentFile=` owned by root, mode 600. For an existing unit, add these in
  a drop-in (`sudo systemctl edit <unit>`).
- **Check:** `systemd-analyze security <unit>` scores below 5, and the app
  still works.
- Updates: the runtime (Node, Python) comes from apt or a pinned version you
  update in the monthly window (8.4); app dependencies follow 9.6.

## 10. Final verification

All must pass. Report them to the human as a checklist.

```bash
# from outside (not on the server, not via the tailnet)
nmap -Pn -T4 --top-ports 1000 <PUBLIC_IPV4>          # nothing open
nmap -sU -Pn -T4 --top-ports 50 <PUBLIC_IPV4>        # no unexpected UDP service
nmap -sU -Pn -p 41641 <PUBLIC_IPV4>                  # expected Tailscale transport
for h in <each public hostname>; do curl -s -o /dev/null -w "%{http_code} $h\n" "https://$h/"; done
dig +short <host>                                     # Cloudflare addresses, not the server IP
tailscale ping <server>                               # "via <ip>:41641" = direct
nc -zv -w3 <laptop 100.x> <open port>                 # run on the server: must fail

# on the server
sudo ufw status verbose                               # Phase 3 plus documented exceptions only
docker ps --format '{{.Names}} {{.Ports}}' | grep -- '->' | grep -vE '127\.0\.0\.1:|\[::1\]:'   # empty
for id in $(docker ps -q); do [ "$(docker inspect -f '{{.HostConfig.NetworkMode}}' "$id")" = host ] && docker inspect -f '{{.Name}} network=host' "$id"; done
ss -tulpnH | grep -vE '127\.0\.0\.1|\[::1\]|100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.|fd7a:115c:a1e0'  # explain every line
sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication) '       # both "no"
grep -RniE '^[[:space:]]*Match[[:space:]]' /etc/ssh/sshd_config /etc/ssh/sshd_config.d 2>/dev/null || true
ls /var/run/reboot-required 2>/dev/null || echo "no reboot pending"
systemctl is-active cloudflared tailscaled unattended-upgrades
```

---

## Appendix A: new server, never exposed

For a server you create yourself, nothing needs to be closed afterwards if it is
never open. Create it with the cloud firewall attached and let cloud-init join
the tailnet, so public SSH is never used:

```bash
cat > user-data.yml <<'EOF'
#cloud-config
package_update: true
package_upgrade: true
packages: [ufw, unattended-upgrades]
runcmd:
  - curl -fsSL https://tailscale.com/install.sh | sh
  - tailscale up --auth-key=REPLACE_WITH_KEY --advertise-tags=tag:server
  - ufw default deny incoming
  - ufw default allow outgoing
  - ufw allow in on tailscale0 to any port 22 proto tcp
  - ufw allow 41641/udp
  - ufw --force enable
EOF
hcloud server create --name <name> --type <type> --image ubuntu-24.04 \
  --location <loc> --ssh-key <key-name> --firewall tailscale-only --user-data-from-file user-data.yml
```

**Ubuntu 26.04 on Hetzner (seen 2026-12-11):**

- cloud-init's network step fails on Hetzner's 26.04 image: it expects `eth0`,
  the NIC is `enp1s0`. After the first boot, check `cloud-init status --long`
  and that `runcmd` ran (`tailscale status`, `ufw status`). Then disable
  cloud-init so it does not touch the network on later boots:
  `sudo touch /etc/cloud/cloud-init.disabled`, reboot once, and confirm the
  server comes back on the tailnet.
- `sudo` is sudo-rs. Most commands work unchanged; check any sudoers drop-in
  with `sudo visudo -c` before you log out, and test flags your scripts depend
  on.
- Use `--image ubuntu-26.04` above only after the human agrees; 24.04 is still
  supported and better known.

The auth key ends up in the server's cloud-init data: use a **one-off, tagged,
pre-approved** key with a short expiry and leave the device's **Ephemeral**
setting off. Delete `user-data.yml` locally and revoke the key after bootstrap.
Then continue with Phase 4 onward over the tailnet.

## Appendix B: choosing the Hetzner server

Decide this with the human before creating anything; some of it cannot be
changed later. Check live prices and stock instead of trusting the numbers
below: `hcloud server-type list` and
`curl -s -H "Authorization: Bearer $TOKEN" https://api.hetzner.cloud/v1/server_types`
(`prices[]` per location, `locations[].available`).

**The lines** (shared vCPU unless noted):

| Line | Arch | What it is | Watch out |
| --- | --- | --- | --- |
| CX (Cost-Optimized) | x86 | Cheapest x86, older hardware | Often "Limited availability": sold out for create *and* rescale |
| CAX | ARM64 (Ampere) | Cheapest per GB RAM | Every image and binary must exist for arm64 |
| CPX (Regular Performance) | x86 (AMD) | Newer hardware, usually in stock | Several times the CX price at the same size |
| CCX (General Purpose) | x86, dedicated vCPU | Predictable CPU | Only worth it for sustained CPU load |

CX prices seen on 2026-10-23 (EUR/month, excl. VAT): CX23 2 vCPU / 4 GB /
40 GB = 5.49; CX33 4 / 8 / 80 = 8.49; CX43 8 / 16 / 160 = 15.99;
CX53 16 / 32 / 320 = 29.49. For comparison, CPX42 (8 vCPU / 16 GB) cost
69.49 on 2026-09-29. On 2026-12-11 CX23 showed "Limited availability" and a
new server became a CPX22 in `fsn1` at 19.49: its 80 GB disk means it can
never be rescaled down to a CX23 (40 GB) later.

**How to choose:**

1. **RAM is the constraint, not CPU.** Size for memory (see 9.3 for real
   numbers). Rough guide: static sites and a few small containers -> 4 GB;
   a dozen containers with a database, or 1-3 agent sessions -> 8 GB;
   many agent sessions, headless browsers or heavy builds -> 16 GB.
2. **The cheapest sensible default is CX23** (4 GB) for websites behind the
   tunnel, **CX33** (8 GB) as soon as agents run on the server. With the
   tunnel and Tailscale there is no reason to pay for more CPU to "handle
   traffic": Cloudflare absorbs that.
3. **Pick x86 unless you are sure about ARM.** An in-place rescale stays within
   the same architecture. If a required image later has no arm64 build, moving
   to x86 means rebuilding or migrating to another server.
4. **Pick the disk you will need at creation time.** The root disk can only
   grow through a rescale, which needs stock of the target type in the same
   location (the cheap lines are often sold out). Growing is irreversible and
   blocks downgrades. Otherwise add a Volume (separately billed, grows online).
5. **Location:** nearest to the users, and where the type is in stock (a server
   never moves location; a rescale stays there). EU: `nbg1`, `fsn1`, `hel1`.
6. **Keep the public IPv4** (small monthly fee). An IPv6-only server breaks
   outbound calls to services without IPv6, GitHub included.
7. **Backups:** +20 % of the server price. Worth it for anything with state;
   skip for a disposable box whose code lives in git.
8. **Legacy prices:** an older server may run on a rate that no longer exists.
   Rescaling off it loses that rate for good. Check the invoice first.
9. **When the type you want is sold out:** poll the API above every 10 minutes
   and alert the human when `available` turns true; stock often returns within
   days.

## Appendix C: provider notes (Hetzner)

- A **rescale** stays in the same location and needs stock of the target type.
  The cheap lines (CX, CAX) are often sold out; the console then says "Not
  available". The API shows stock per location under
  `GET /v1/server_types` -> `locations[].available` (the older
  `/v1/datacenters` server-type lists were removed in 2026).
- "CPU and RAM only" keeps the disk size and allows a later downgrade. Growing
  the disk is irreversible.
- Volumes can be added and grown while the server runs; the root disk cannot.
- Legacy prices disappear when you rescale off them. Check before you move.
