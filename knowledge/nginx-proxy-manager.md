---
topic: nginx-proxy-manager
category: knowledge
tags: [knowledge, nginx-proxy-manager]
updated_at: 2026-12-31T07:00:47.350559+00:00
compacted_at: 2026-12-24T07:31:12.190620+00:00
compacted_bullets: 13
compacted_chars: 3241
confidence: 0.95
---

# Knowledge: Nginx-Proxy-Manager

## Access Control & Custom Config

- Add `include /data/nginx/custom/admin_allowlist.conf;` in
  `/data/nginx/custom/server_proxy.conf` to enforce default-deny on all existing
  and future proxy hosts (preserve `proxy_redirect http:// https://;` if
  present).
- Opt individual public hosts out with `allow all;` in the host's Advanced tab,
  or carve out webhook routes with `location /listener/github/ { allow all;
  ... }`.
- Set **Default Site** to `444` (No Response) to drop connections for unmatched
  hostnames.
- Both `unraid-nas` and `pi-studio` map Nginx-generated `403`s (from
  `admin_allowlist.conf` `deny all;`) to `444` in
  `/data/nginx/custom/server_proxy.conf` so off-VPN background SPA requests do
  not trigger CrowdSec `http-probing` or `http-generic-403-bf` bans:
  ```nginx
  error_page 403 = @deny_drop;
  location @deny_drop { allow all; auth_basic off; return 444; }
  ```
  With `proxy_intercept_errors` off, upstream app `403`s pass through
  untouched.
- A stock `alpine:latest` sidecar with `pid: "service:nginx-proxy-manager"` can
  poll DDNS hostnames, regenerate `/data/nginx/custom/admin_allowlist.conf`, and
  send `SIGHUP` to the nginx master process without `/var/run/docker.sock` or a
  custom image.
- Validate config changes with `nginx -t` and reload via `nginx -s reload`;
  files in `/data/nginx/custom/` persist across container restarts and updates.
- To test allowlist behavior from inside the `nginx-proxy-manager` container,
  request `[::1]:443` for `deny all;` and `127.0.0.1:443` for allowlisted
  traffic.

## TLS, Redirects & Certificates

- When NPM terminates TLS and forwards over HTTP (`set $forward_scheme http;`),
  ASP.NET Core `*arr` apps (Radarr, Sonarr, Lidarr, Prowlarr) ignore
  `X-Forwarded-Proto` from untrusted proxy IPs and emit `302` redirects with
  absolute `http://` `Location` headers (e.g., `/login?returnUrl=%2F`), breaking
  non-HSTS clients when inbound port 80 is closed.
- Fix globally with `proxy_redirect http:// https://;` in
  `/data/nginx/custom/server_proxy.conf`.
- Cabin Let's Encrypt renewal configs in `/etc/letsencrypt/renewal/` (including
  `npm-3` for `*.klinker-cabin.computer` and `klinker-cabin.computer`) use
  `authenticator = dns-cloudflare` (`dns-01`, 120s propagation), so inbound port
  80 is not needed for renewals.

## Troubleshooting

- **Blank Proxy Hosts page** (other NPM pages work): usually malformed JSON in
  `/data/database.sqlite` `proxy_host` (`domain_names`, `locations`, or `meta`
  columns, e.g., unquoted keys/strings) or orphaned
  `certificate_id`/`access_list_id` references breaking `GET
  /api/nginx/proxy-hosts?expand=owner,access_list,certificate`.
- **`tlsv1 unrecognized name`** (`SSL alert number 112` /
  `TLSV1_UNRECOGNIZED_NAME`): no matching server block for the requested SNI
  hostname (e.g., after deleting a host). Check the NPM Audit Log on
  `unraid-nas` (`192.168.1.95`) for recent deletions.
- **Stale/broken UI after app cutover**: having **Cache Assets** enabled (e.g.,
  `ai.klinker-cabin.computer` in `83.conf`) includes `assets.conf`, caching
  `.js`/`.css` for 30 minutes and breaking transitions between apps on the same
  domain (such as Strata to Basalt).

- When an upstream LAN host shuts down or reboots, NPM (`openresty`) error logs
transition from `111: Connection refused` (host up, service port stopped) to
`113: No route to host` (host offline), accompanied by `502 Bad Gateway`,
`Destination Host Unreachable` on ping, and an `INCOMPLETE` ARP entry on `br0`.
