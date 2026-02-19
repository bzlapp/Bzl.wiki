# Quick Start

## Local run

1. Install Node.js 18+
2. In repo root:
   - `npm install`
   - `npm start`
3. Open `http://localhost:3000`

## Optional launch helpers

- `npm run launch` (opens URL when healthy)
- `npm run launch:tunnel` (quick tunnel flow)
- `npm run launcher:ui` (GUI launcher)

## Health endpoint

- `GET /api/health`

## First account

- Create from host machine:
  - `node scripts/create-user.js <username>`

If no users exist, first-user creation is available from localhost UI.
