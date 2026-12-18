# Caners-Lab – Cloud Monitoring & Infrastructure Lab

Zentrales Monitoring- und Infrastruktur-Projekt auf einer Microsoft Azure Ubuntu-VM, aufgebaut im Rahmen meiner Umschulung zum Fachinformatiker für Systemintegration (FiSi).

## Architektur & Stack

* **Cloud-Plattform:** Microsoft Azure (Linux VM)
* **Betriebssystem:** Ubuntu 24.04 LTS
* **Webserver / Reverse Proxy:** Nginx
* **Containerisierung:** Docker & Docker Compose
* **Monitoring:** Uptime Kuma
* **Sicherheit:** UFW (Firewall), Fail2ban (`sshd`), HTTP Basic Auth für interne Endpunkte
* **Domain & TLS (vorbereitet):** `caners-lab.me` + Certbot (Let's Encrypt)

## Routing & Endpunkte

| Pfad | Funktion | Zugriff |
| :--- | :--- | :--- |
| `/` | Dark-Mode-Landingpage (`index.html`) | Öffentlich |
| `/status` | Öffentliche Statusseite (Uptime Kuma) | Öffentlich |
| `/health` | Live-Health-Dashboard (Dienste, RAM/Disk, Fail2ban, Docker) | Basic Auth |
| `/api/health` | JSON-API für automatisierte Statusabfragen | Öffentlich |

## Sicherheitskonzept

* **Firewall (UFW):** Eingehender Traffic ist standardmäßig blockiert (`deny incoming`). Freigegeben sind nur `22/tcp` (OpenSSH), `80/tcp` (HTTP), `443/tcp` (HTTPS) und aktuell `3001/tcp` (Uptime Kuma).
* **Brute-Force-Schutz (Fail2ban):** Überwacht `sshd` und sperrt wiederholte fehlgeschlagene Login-Versuche automatisch.
* **Reverse Proxy (Nginx):** Bündelt alle Webdienste hinter einer einheitlichen Oberfläche und schützt `/health` per `.htpasswd` (Basic Auth).

## Screenshots


```markdown
## Screenshots

![Caners-Lab Dashboard](docs/dashboard.png)
![Live Health Status](docs/health.png)
![Uptime Kuma Statusseite](docs/status1.png)
