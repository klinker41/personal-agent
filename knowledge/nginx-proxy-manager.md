---
topic: nginx-proxy-manager
category: knowledge
tags: [knowledge, nginx-proxy-manager]
updated_at: 2026-12-23T07:01:14.032451+00:00
confidence: 0.95
---

# Knowledge: Nginx-Proxy-Manager

- When the Nginx Proxy Manager (NPM) Proxy Hosts page renders a blank screen
while other pages work normally, it is typically caused by malformed JSON in
`/data/database.sqlite` within the `proxy_host` table (`domain_names`,
`locations`, or `meta` columns, such as unquoted keys or strings) or orphaned
`certificate_id`/`access_list_id` references that break `GET
/api/nginx/proxy-hosts?expand=owner,access_list,certificate`.

- TLS handshake failures with `tlsv1 unrecognized name` (`SSL alert number 112`
/ `TLSV1_UNRECOGNIZED_NAME`) during SNI negotiation indicate Nginx Proxy Manager
has no matching server block for the requested hostname (such as after a proxy
host is deleted); check the NPM Audit Log on `unraid-nas` (`192.168.1.95`) to
confirm recent deletions.

- When NPM terminates TLS and forwards over plain HTTP
(`set $forward_scheme http;`), ASP.NET Core `*arr` apps (Radarr, Sonarr, Lidarr,
Prowlarr) ignore `X-Forwarded-Proto` from untrusted proxy IPs and emit `302`
redirects with absolute `http://` `Location` headers (e.g.,
`/login?returnUrl=%2F`), breaking non-HSTS clients when inbound port 80 is
closed.
- Adding `proxy_redirect http:// https://;` to
`/data/nginx/custom/server_proxy.conf` inside `nginx-proxy-manager` (validated
with `nginx -t` and reloaded via `nginx -s reload`) globally rewrites upstream
`http://` `Location` headers to `https://` and persists across container
restarts and updates.
- Cabin Let's Encrypt renewal configs in `/etc/letsencrypt/renewal/` (including
`npm-3` for `*.klinker-cabin.computer` and `klinker-cabin.computer`) use
`authenticator = dns-cloudflare` (`dns-01`, 120s propagation), so inbound port
80 is not required for certificate renewals.

- Putting include /data/nginx/custom/admin_allowlist.conf; inside
/data/nginx/custom/server_proxy.conf enforces default-deny on all existing and
future proxy hosts (preserve proxy_redirect http:// https://; if already
present); opt individual public hosts out with allow all; in the host's Advanced
tab.
- Setting Default Site to 444 (No Response) drops connections for unmatched
hostnames.
- A stock alpine:latest sidecar with pid: "service:nginx-proxy-manager" can poll
DDNS hostnames, regenerate /data/nginx/custom/admin_allowlist.conf, and send
SIGHUP to the nginx master process without /var/run/docker.sock or a custom
Docker image.
- A location /listener/github/ { allow all; ... } block can carve out webhook
access inside an otherwise IP-restricted NPM proxy host.

- Having Cache Assets enabled on an NPM proxy host (e.g.,
ai.klinker-cabin.computer in 83.conf) includes assets.conf, caching .js/.css for
30 minutes and causing stale/broken UI rendering when cutting over between
different apps (such as Strata to Basalt) on the same domain.
