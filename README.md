# Inventory Manager v0.7.13

Self-hosted multi-account stock and sales manager designed for barcode-scanner Android devices, tablets and desktop browsers.

**Current source release: 0.7.13.** Scan an item barcode to mark it sold; Photo Shoot now has single-scanner ownership, continuous barcode entry, pending/unassigned photo handling, duplicate review, and manual assign/discard controls. See [CHANGELOG.md](CHANGELOG.md) for version-specific changes.

## Security model

Inventory Manager is a multi-account data application. Normal user authentication is delegated to **Authentik using OpenID Connect (OIDC)** when enabled. Inventory Manager does not create or store Authentik passwords. Authentik handles sign-in, password reset/recovery, MFA, account disabling and passkeys/WebAuthn when enabled there.

Each local account retains its own inventory database, photos and backups. Authenticated identities are permanently mapped with the OIDC `sub` claim; email is profile information only and is not the permanent identity key. Tenant selection happens on the server before database paths are resolved, so frontend filtering cannot grant access to another account's inventory.

## Install

```bash
git clone https://github.com/adamrfreeman644/stock-take.git
cd stock-take
cp .env.example .env
# Configure Authentik/OIDC and other deployment values.
docker compose up -d --build
```

Open `http://SERVER-IP:1975` on a trusted LAN or your HTTPS reverse-proxy URL.

Health check:

```text
http://SERVER-IP:1975/health
```

## Authentik setup

Create an OAuth2/OpenID Provider and Application in Authentik for Inventory Manager. Use Authorization Code flow and a confidential client. Set the redirect URI exactly to the externally reachable callback, for example:

```text
https://inventory.example.com/auth/callback
```

Copy `.env.example` to `.env` and set the OIDC values. For HTTPS deployments set `COOKIE_SECURE=true`.

Do not put the client secret in Git.

## Persistent data

- `./data/` — platform database plus isolated account databases
- `./photos/` — isolated account photo libraries and preserved crop originals
- `./backups/` — automatic, manual and pre-restore database backups

These mounts are separate from the application image, so rebuilding or updating the container does not replace inventory data.

## Managed Inventory updater

The current Compose project runs `inventory-manager` and `inventory-updater` as separate services. The dedicated updater is deliberately inside the managed Inventory Compose project (0.7.12 onward) and is the only one with Docker socket access. It reads explicit update/check requests from its persistent updater-state directory, uses the project's Git checkout and origin, preserves host bind mounts, and recreates the Inventory service using the stable Compose project name. Application data, photos and backups remain mounted separately.

Use the existing Updates page for update checks/install. Do not remove the dedicated updater merely because older documentation described a shared updater. Verify the current Compose file and live service status when migrating older installations. Preserve the configured project name, data paths and Git origin.

## Existing inventory features

The release preserves parent products with unique physical-item barcodes, quantity tracking, PayPal POS CSV import/export, dashboards, permanent sales history, events/pop-up shops, activity/undo, barcode search, archive/restore, automatic/manual backups, photo management, Photo Shoot workflow and existing inventory behaviour.

## Updating

Open the app's Updates page and use **Check Again** or **Install Update**. Confirm the installed version through `/health`; it should match the intended release's root `VERSION` file. Keep the persistent data and photo mounts intact.

## Troubleshooting updates

Check the Inventory Manager health endpoint and its dedicated updater logs:

```bash
curl http://127.0.0.1:1975/health
docker logs inventory-updater
```

See the current Compose file and `updater.sh` for the current request files, Git and Compose workflow.
