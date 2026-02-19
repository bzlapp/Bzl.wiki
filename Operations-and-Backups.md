# Operations and Backups

## Backup

- `npm run backup-data`

## Restore

- List: `node scripts/restore-data.js --list`
- Restore latest: `npm run restore-data -- --yes`
- Restore named: `npm run restore-data -- --name <backup-folder> --yes`

## Reliability (Windows)

- Supervised runner: `npm run start:supervised`
- Install startup task:
  - `powershell -ExecutionPolicy Bypass -File .\scripts\install-windows-startup.ps1`

## Verify runtime

- Check `GET /api/health`
- Confirm websocket clients connect
