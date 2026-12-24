# NovaMart Vulnerable Lab

A fake online store that is **intentionally insecure**, for practising web security.

> ⚠️ Run it only on your own computer. Never on a public server.

**Vulnerabilities:** SQLi (auth bypass, error-based) · File upload RCE · XSS (reflected, stored) · CSRF

## 1. Install Docker
```bash
sudo apt update && sudo apt install -y docker.io docker-compose-plugin unzip
```
(Windows/macOS: install Docker Desktop.)

## 2. Download and start
```bash
unzip novamart-lab.zip
cd novamart-lab
sudo docker compose up -d --build
```
Wait about 30 seconds for the database to start.

## 3. Open
- Store: http://127.0.0.1:8080
- Login: `alice / alice123` or `bob / bob123`
