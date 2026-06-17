# Caddy Auto-TLS Setup

> Zero-config HTTPS for multi-domain self-hosted services

## What it does

Caddy reverse proxy configuration with automatic Let's Encrypt certificate provisioning for multiple subdomains. Handles TLS termination, HTTP→HTTPS redirect, and internal routing — no manual certificate management.

## Caddyfile structure

```
{$N8N_HOST} {
    reverse_proxy n8n:5678
}

{$GATEWAY_HOST} {
    reverse_proxy gateway:8000
}
```

## Key learnings documented

- `env_file: .env` **must** be set in docker-compose for `{$VAR}` expansion — without it Caddy defaults to `localhost` silently
- Caddy autosave requires full container removal after config changes, not just restart
- `ACME_EMAIL` must be a real address — Let's Encrypt silently fails with placeholder values
- sslip.io works as a free wildcard DNS for VPS IPs without domain ownership

## Stack

`Caddy 2` · `Let's Encrypt` · `Docker Compose` · `sslip.io`

## Status

Production — serving TLS for 3 subdomains on Hetzner VPS
