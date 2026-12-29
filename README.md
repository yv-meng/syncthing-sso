# Syncthing File Sync Hub (syncthing-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Syncthing.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/rest/noauth/health` probes the configured upstream Syncthing
  `/rest/noauth/health` endpoint (default `http://127.0.0.1:8384`).
- **Webhook bridge**: `POST /v2/proxy/syncthing-sso/api/webhook` normalizes Syncthing event payloads
  (`type`/`action` or `event` strings; `device`/`folder`/`file`/`share`/`user`/`data` blocks):
  - devices: `device-connected`/`device-updated` (low), `device-disconnected`/`device-paused` (medium), `device-deleted`/`device-error` (high)
  - folders / shares: `folder-created`/`folder-updated`/`share-offered`/`share-accepted` (low), `folder-deleted`/`folder-paused`/`share-rejected` (medium), `folder-error` (high)
  - files: `file-synced`/`file-deleted` (low), `file-conflict` (medium), `file-error` (high)
  - backups / users / auth: `backup-*`, `user-*`, `login-failed` (high), `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=syncthing-sso --name="Syncthing File Sync Hub" \
  --adapter=syncthing --upstream=http://127.0.0.1:8384 \
  --repo=https://github.com/yv-meng/syncthing-sso --version=1.0.0
python3 test_deb_local.py syncthing-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/syncthing-sso.sock` | TOS platform proxy |
| `/usr/local/syncthing-sso/data`, `logs` | config + audit logs |
| system user/group `syncthing-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
