# Self Hosting

## LAN access

- Run Bzl on host device
- Share `http://<host-ip>:3000`
- Allow inbound Node traffic in firewall

## Internet access

Use Cloudflare tunnel:

1. `winget install Cloudflare.cloudflared`
2. Start Bzl
3. `cloudflared tunnel --url http://localhost:3000`
4. Share the HTTPS URL

## Updating a live instance

Recommended sequence:

1. Backup: `npm run backup-data`
2. Pull latest code
3. `npm install`
4. Restart service
5. Validate `/api/health`

See repo doc: `docs/SERVER_UPDATE.md`.
