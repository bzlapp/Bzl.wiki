# Directory Plugins

Directory flow was simplified.

## Current model

- Publisher sends instance metadata to Directory Server
- No shared secret/token is required
- New announces are `pending` by default
- Directory owner approves/rejects entries in moderation tab
- Public directory list exposes only `approved` entries

## Publisher inputs

- Directory URL
- Bzl instance name
- Optional description/version/registration-code flag

Instance URL is inferred from current origin.

## Owner controls (Directory Server mod tab)

- Approve entry
- Reject entry (optional reason)
- Hide entry from public list
- Block host
- Delete entry
