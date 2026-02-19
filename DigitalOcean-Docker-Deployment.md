# DigitalOcean Docker Deployment

This guide covers a production-style setup for running Bzl on a DigitalOcean Ubuntu droplet with Docker Compose.

## 1) Create the droplet

- Provider: DigitalOcean
- Image: Ubuntu 24.04 LTS (or 22.04 LTS)
- Size: start at 1 vCPU / 2 GB RAM
- Auth: SSH key (recommended), not password
- Networking: enable IPv4 (and IPv6 if you use it)

After create, note:

- Droplet public IP
- SSH user (usually `root`)

## 2) Initial server hardening

SSH in:

```bash
ssh root@<DROPLET_IP>
```

Update packages:

```bash
apt update && apt upgrade -y
```

Optional but recommended: create a non-root sudo user and use it for day-to-day operations.

## 3) Install Docker + Compose plugin

Install Docker Engine from Docker's official apt repo:

```bash
apt install -y ca-certificates curl gnupg
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo $VERSION_CODENAME) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable docker
systemctl start docker
```

Verify:

```bash
docker --version
docker compose version
```

## 4) Open firewall ports

If using UFW:

```bash
ufw allow OpenSSH
ufw allow 3000/tcp
ufw enable
ufw status
```

If you plan to reverse-proxy with HTTPS later, open `80/tcp` and `443/tcp` instead of exposing `3000` publicly.

## 5) Pull Bzl source

Install git if missing:

```bash
apt install -y git
```

Clone and enter repo:

```bash
git clone https://github.com/bzlapp/Bzl.git
cd Bzl
```

## 6) Configure environment

Create `.env` from the sample:

```bash
cp .env.example .env
```

Edit it:

```bash
nano .env
```

Minimum recommended values:

- `PORT=3000`
- `HOST=0.0.0.0`
- `REGISTRATION_CODE=<long-random-secret>` (if public signups should be gated)

Keep other defaults unless you need custom limits.

## 7) Run with Docker Compose

Build and start:

```bash
docker compose up -d --build --remove-orphans
```

Check status:

```bash
docker compose ps
docker compose logs -f bzl
```

Health check:

```bash
curl http://127.0.0.1:3000/api/health
```

Then open from your browser:

```text
http://<DROPLET_IP>:3000
```

## 8) Create first account

Run user creation inside the container:

```bash
docker compose exec bzl node scripts/create-user.js <username>
```

If it asks for password input, complete prompts in the terminal.

## 9) Data persistence

Compose mounts a named Docker volume (`bzl_data`) to `/app/data`, so data survives container restarts/rebuilds.

Important runtime data includes:

- users
- posts/chat state
- reports/logs
- uploads

## 10) Backups and restore

Run backup from inside container:

```bash
docker compose exec bzl npm run backup-data
```

List restore points:

```bash
docker compose exec bzl node scripts/restore-data.js --list
```

Restore latest:

```bash
docker compose exec bzl npm run restore-data -- --yes
```

## 11) Updating Bzl

From repo root on droplet:

```bash
git pull
docker compose up -d --build --remove-orphans
docker compose ps
curl http://127.0.0.1:3000/api/health
```

If clients show stale UI after updates, force browser hard refresh.

## 12) Optional: HTTPS front door

For production internet access, prefer HTTPS via:

- reverse proxy (Caddy/Nginx/Traefik), or
- Cloudflare tunnel

If using a reverse proxy, keep Bzl bound internally on `3000` and expose only `80/443`.

## 13) Common issues

- **Port not reachable**: check UFW + DigitalOcean cloud firewall rules.
- **Container exits on start**: inspect `docker compose logs bzl`.
- **No persistence**: verify `docker volume ls` shows `bzl_data`.
- **Cannot create first user**: run `create-user` command inside running container.

