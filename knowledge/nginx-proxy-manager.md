---
topic: nginx-proxy-manager
category: knowledge
tags: [knowledge, nginx-proxy-manager]
updated_at: 2026-12-09T07:02:29.255643+00:00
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
