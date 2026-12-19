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
- [x] SSH-Hardening (Ed25519-Keys, kein Passwort-/Root-Login) & Benutzerverwaltung umgesetzt
- [x] Rollenverteilung nach *Least Privilege* (Gruppen & `sudoers.d`) eingerichtet und verifiziert
- [x] Automatische Sicherheitsupdates (`unattended-upgrades`) geprüft & aktiv
- [x] UFW-Firewall-Audit durchgeführt & Backend-Ports (`3001`, `8080`) fest auf `127.0.0.1` gebunden (Docker/UFW-Bypass geschlossen)
- [x] Automatische tägliche Backups per `systemd`-Timer eingerichtet & ersten Testlauf verifiziert
- [x] Automatische tägliche Backups per `systemd`-Timer eingerichtet, Off-Site-Kopie (SHA-256) & Restore-Test inkl. SQLite-Integrität verifiziert


## Benutzerverwaltung & SSH-Absicherung

Zur Trennung von Rollen (z. B. `labadmin`, `supporter`) und zur Nachvollziehbarkeit von Zugriffen wird für jede Person bzw. Aufgabe ein eigener Linux-Benutzer mit eigenem **Ed25519-SSH-Schlüsselpaar** eingerichtet. Der Passwort- und Root-Login sind serverseitig deaktiviert (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PermitRootLogin no`, `PubkeyAuthentication yes`).

### 1. SSH-Key lokal erstellen (Windows PowerShell)
Jeder Zugang erhält eine eigene Key-Datei, damit Zugriffe sauber getrennt und einzeln widerrufbar bleiben.

```powershell
# Schlüsselpaar erzeugen (z. B. für labadmin oder supporter)
ssh-keygen -t ed25519 -C "<rolle>-lab" -f "$env:USERPROFILE\.ssh\id_ed25519_<rolle>"

# Öffentlichen Schlüssel anzeigen und kopieren
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_<rolle>.pub"
```

> **Best Practice im Team:** Der private Schlüssel verlässt niemals das Gerät des jeweiligen Benutzers. Jeder erstellt sein Schlüsselpaar lokal und übermittelt dem Administrator ausschließlich den Public Key (`.pub`).

### 2. Benutzer auf dem Ubuntu-Server anlegen & Key hinterlegen
```bash
sudo adduser <benutzer> --disabled-password
sudo mkdir -p /home/<benutzer>/.ssh
sudo chmod 700 /home/<benutzer>/.ssh
printf '%s\n' "<PUBLIC-KEY>" | sudo tee /home/<benutzer>/.ssh/authorized_keys > /dev/null
sudo chmod 600 /home/<benutzer>/.ssh/authorized_keys
sudo chown -R <benutzer>:<benutzer> /home/<benutzer>/.ssh
```

**Fingerprint-Prüfung (Troubleshooting):**
```bash
sudo ssh-keygen -lf /home/<benutzer>/.ssh/authorized_keys
```

### 3. Kurzbefehle über die SSH-Client-Konfiguration (`~/.ssh/config`)
```powershell
@"

Host <kurzname>
    HostName <SERVER-IP>
    User <benutzer>
    IdentityFile $env:USERPROFILE\.ssh\id_ed25519_<rolle>
"@ | Add-Content -Path "$env:USERPROFILE\.ssh\config" -Encoding UTF8
```
Verbindungsaufbau anschließend einfach per `ssh <kurzname>`.

### 4. Offboarding (Zugriff entziehen & Benutzer entfernen)

**Option A – Account sofort sperren (Dateien bleiben erhalten):**
```bash
sudo mv /home/<benutzer>/.ssh/authorized_keys /home/<benutzer>/.ssh/authorized_keys.disabled
sudo usermod -L -s /usr/sbin/nologin <benutzer>
sudo pkill -KILL -u <benutzer>
```

**Option B – Benutzer vollständig inklusive Home-Verzeichnis löschen:**
```bash
sudo pkill -KILL -u <benutzer>
sudo deluser --remove-home <benutzer>
```

### 5. Rollenverteilung (Principle of Least Privilege)

Zugriffsrechte werden strikt nach Aufgabenbereich über Linux-Gruppen und gezielte `sudoers`-Regeln vergeben:

| Rolle | Beispiel-User | Gruppen / Rechte | Aufgabenbereich |
| :--- | :--- | :--- | :--- |
| **Administrator** | `labadmin` | `sudo` | Updates, Konfiguration, Benutzerverwaltung |
| **IT-Support** | `supporter` | `adm`, `systemd-journal` + eingeschränkte `sudoers`-Regel | Log-Analyse (`journalctl`), Status-Checks & gezielter Service-Neustart |

```bash
# Admin-Rechte vergeben
sudo usermod -aG sudo labadmin

# Support-Rolle: Lesezugriff auf Logs ohne volle Admin-Rechte
sudo usermod -aG adm,systemd-journal supporter

# Support-Rolle: Gezieltes Recht für Nginx-Status & -Neustart (via /etc/sudoers.d/)
echo "supporter ALL=(root) NOPASSWD: /usr/bin/systemctl status nginx, /usr/bin/systemctl restart nginx" | sudo tee /etc/sudoers.d/supporter > /dev/null
sudo chmod 440 /etc/sudoers.d/supporter
sudo visudo -c
```

## Updates, Firewall-Audit & Backend-Härtung

### 1. Automatische Sicherheitsupdates (`unattended-upgrades`)
Die automatische Installation von Sicherheitsupdates wurde verifiziert (`unattended-upgrades.service` ist `active`, Trockenlauf ohne Konflikte oder ausstehenden Neustart):

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
# APT::Periodic::Update-Package-Lists "1";
# APT::Periodic::Unattended-Upgrade "1";

systemctl is-active unattended-upgrades.service
sudo unattended-upgrades --dry-run --debug
```

### 2. UFW-Firewall-Audit
UFW ist aktiv mit restriktiver Standardrichtlinie (`deny incoming`, `deny routed`, `allow outgoing`). Freigegeben sind ausschließlich SSH und Web-Traffic (IPv4 & IPv6):

* `22/tcp` (`OpenSSH`)
* `80/tcp` (`Nginx HTTP` → 301-Redirect auf HTTPS)
* `443/tcp` (`HTTPS`)

Zusätzlich blockt die vorgelagerte **Azure Network Security Group (NSG)** alle nicht freigegebenen Ports von außen (verifiziert per `Test-NetConnection` auf `443` → `True`, `3001` → `False`).

### 3. Finding & Fix: Docker/UFW-Bypass & Loopback-Bindung
Beim Audit der lauschenden Ports (`sudo ss -tulpn`) fiel auf, dass beide Backends ursprünglich auf allen Schnittstellen (`0.0.0.0` / `[::]`) lauschten:

* **Uptime Kuma (`3001`):** Docker setzt eigene `iptables`-Regeln und umgeht damit UFW standardmäßig. Ein reines UFW-`deny` schützt veröffentlichte Container-Ports auf Host-Ebene nicht.
* **Healthstatus App (`8080`):** Band ebenfalls auf `0.0.0.0:8080` statt nur lokal.

**Behebung (Defense in Depth):**
* **Docker Compose (`docker-compose.yml`):** Port-Mapping auf Loopback eingeschränkt und Container neu gestartet (persistentes Volume `uptime-kuma` bleibt erhalten):
  ```yaml
  ports:
    - "127.0.0.1:3001:3001"
  ```
  ```bash
  sudo docker compose up -d
  ```
* **Flask Healthstatus App (`status-app.service`):** Bind-Adresse in `app.py` von `0.0.0.0` auf `127.0.0.1` umgestellt und Dienst neu gestartet:
  ```python
  app.run(host="127.0.0.1", port=8080)
  ```
  ```bash
  sudo systemctl restart status-app.service
  ```

**Verifizierung nach dem Fix:**
```bash
sudo ss -tlnp | grep -E ':(3001|8080)\b'
# Ergebnis: ausschließlich 127.0.0.1:3001 und 127.0.0.1:8080

curl -I https://caners-lab.me/status      # 302 -> /status/status
curl -I https://caners-lab.me/api/health  # 200 OK
```



## Automatisierte Backups (`systemd`-Timer)

Ein täglicher `systemd`-Timer sichert alle relevanten Konfigurationen und Daten automatisch in `/var/backups/caners-lab/` (jeweils um `03:00 UTC` / `04:00 MEZ`, `Persistent=true` holt verpasste Läufe nach):

* **Gesicherte Pfade:** `/etc/nginx` (inkl. `.htpasswd`), `/etc/letsencrypt`, `/etc/fail2ban/jail.local`, `/etc/sudoers.d/supporter`, `/etc/systemd/system/status-app.service`, `/home/Caner/caners-lab/docker-compose.yml`, `/home/Caner/status-app`, `/var/lib/docker/volumes/uptime-kuma/_data`
* **Konsistenz:** Für eine konsistente SQLite-Sicherung stoppt das Skript `uptime-kuma` kurz und startet den Container per `trap` garantiert wieder (auch im Fehlerfall).
* **Zugriffsschutz & Aufbewahrung:** Backup-Ordner `chmod 700`, Archive `chmod 600` (`root:root`). Ältere Archive als **14 Tage** werden automatisch bereinigt.

**Wichtige Komponenten & Befehle:**
```bash
# Skript: /usr/local/sbin/caners-lab-backup.sh
# Units:  /etc/systemd/system/caners-lab-backup.{service,timer}

# Status & nächsten Lauf prüfen
systemctl list-timers caners-lab-backup.timer

# Manuelles Backup auslösen & Log prüfen
sudo systemctl start caners-lab-backup.service
sudo journalctl -u caners-lab-backup.service -n 10 --no-pager

# Vorhandene Backups anzeigen
sudo ls -lh /var/backups/caners-lab/
```

> **Hinweis zur 3-2-1-Regel:** Das lokale Archiv schützt vor Fehlkonfigurationen und versehentlichem Löschen, ersetzt aber kein **Off-Site-Backup** bei einem Ausfall der gesamten VM. Dafür sollten Archive regelmäßig extern (z. B. lokal per `scp`/SFTP oder in Cloud-Storage) abgelegt werden.


## Off-Site-Backup & Restore-Test (3-2-1-Regel)
Das Backup wird nicht nur lokal auf der VM vorgehalten, sondern zusätzlich extern gesichert und regelmäßig auf Wiederherstellbarkeit geprüft:

1. **Off-Site-Übertragung:** Archiv über einen geschützten Export-Ordner (`chmod 700` / `chmod 600`) per SFTP/SCP auf ein separates lokales System kopieren und den Export-Ordner auf dem Server anschließend entfernen.
2. **Integritätsprüfung (SHA-256):** Hash auf Server und Zielsystem abgleichen:
   ```bash
   # Server
   sha256sum ~/backup-export/<archivname>.tar.gz
   ```
   ```powershell
   # Windows PowerShell
   Get-FileHash "<pfad-zum-archiv>.tar.gz" -Algorithm SHA256
   ```
3. **Gefahrloser Restore-Test in `/tmp`:** Entpacken in ein temporäres Verzeichnis (ohne laufende Dienste zu berühren) und SQLite-Integritätsprüfung der Uptime-Kuma-Datenbank:
   ```bash
   TEST_DIR=$(mktemp -d /tmp/caners-lab-restore-XXXXXX)
   LATEST=$(sudo sh -c 'ls -1t /var/backups/caners-lab/caners-lab_*.tar.gz | head -n 1')
   sudo tar -xzf "$LATEST" -C "$TEST_DIR"
   sudo python3 -c 'import sqlite3, sys; c = sqlite3.connect(sys.argv[1]); print("SQLite integrity:", c.execute("PRAGMA integrity_check;").fetchall()); c.close()' "$TEST_DIR/var/lib/docker/volumes/uptime-kuma/_data/kuma.db"
   sudo rm -rf "$TEST_DIR"
   ```
   Ergebnis des Tests: Alle gesicherten Verzeichnisse (`/etc/nginx`, `status-app`, Uptime-Kuma-Volume) vollständig, `SQLite integrity: [('ok',)]`.
