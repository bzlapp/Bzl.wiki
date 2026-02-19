# Release Process

## Prepare

1. Final sanity test (`/api/health`, core screens, auth, chat)
2. Sync `CLEAN_INSTALL` runtime files if needed
3. Bump version in:
   - `package.json`
   - `package-lock.json`
   - `CLEAN_INSTALL/package.json`
   - `CLEAN_INSTALL/package-lock.json`

## Build artifacts

- Clean install zip:
  - `npm run build:clean-install-zip`
- Plugin zips (if changed):
  - `node scripts/build-directory-server-plugin.js`
  - `node scripts/build-directory-publisher-plugin.js`

## Publish checklist

- Tag/release notes
- Attach `dist/Bzl-CLEAN_INSTALL-vX.Y.Z.zip`
- Include migration notes for plugin behavior changes
