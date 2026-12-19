# Caners-Lab – Monitoring & Reverse Proxy

Self-Hosted Monitoring- und Reverse-Proxy-Setup auf `caners-lab.me` mit **Nginx**, **Certbot (Let's Encrypt)**, **Uptime Kuma** und einer **Healthstatus App**.

## Architektur & Routing

- **HTTP → HTTPS:** Port `80` leitet dauerhaft (`301`) auf `https://caners-lab.me` um.
- **TLS:** Verwaltet über Certbot (Let's Encrypt) auf Port `443`.
- **Uptime Kuma (`127.0.0.1:3001`):**
  - `/status` → `302`-Weiterleitung auf `/status/status`
  - `/status/*` & `/dashboard` → Reverse Proxy mit WebSocket-Unterstützung
  - `/assets/`, `/upload/`, `/socket.io/`, `/api/status-page/` → Weiterleitung an das lokale Backend
- **Healthstatus App (`127.0.0.1:8080`):**
  - `/health` → geschützt per Basic Auth über `/etc/nginx/.htpasswd`
  - `/api/health` → Weiterleitung an das lokale Backend

## Sicherheit & Härtung

- Die Backend-Ports (`3001`, `8080`) sind **nicht öffentlich** erreichbar; Nginx leitet den Traffic ausschließlich über `127.0.0.1` weiter.
- Nicht zugeordnete Pfade im Root-Verzeichnis (`/var/www/html`) liefern einen `404`-Fehler zurück.

## Status

- [x] TLS aktiv & automatische HTTPS-Weiterleitung eingerichtet
- [x] Reverse-Proxy-Regeln für Statusseite, Uploads, WebSockets und API verifiziert
- [x] Eigenes Status-Symbol & Live-Monitore verifiziert
