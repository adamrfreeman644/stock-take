# Changelog

## 0.7.13 — Quick barcode sales

- Add quick barcode scanning to mark items sold.

## 0.7.12 — Managed Inventory Compose updater

- Keep the dedicated updater inside the managed Compose project and configure a stable project name.

## 0.7.11 — Unassigned photos

- Add manual assign and discard actions to the unassigned photo queue.

## 0.7.10 — Duplicate photo review

- Persist duplicate listing photos pending removal review and display the review queue.

## 0.7.9 — Duplicate photo destination

- Report where duplicate listing photos are already used.

## 0.7.8 — Mobile duplicate previews

- Keep duplicate photo previews compact on mobile.

## 0.7.7 — Held photos

- Show held unassigned photos on the Photo Shoot page.

## 0.7.6 — Duplicate uploads

- Make skipped duplicate uploads obvious.

## 0.7.5 — Pending listings

- Show preview thumbnails for pending Photo Shoot items.

## 0.7.4 — Continuous scanning

- Submit barcode scans without closing the scanner popup.

## 0.7.3 — Photo Shoot resilience

- Keep the Stage and Assign label visible on mobile; improve scanner leases, interrupted uploads and cross-platform UI resilience.

## 0.7.2 — Single-scanner lock

- Show the active session and enforce one server-side Photo Shoot scanner owner.

## 0.7.1 — Local scanner popup

- Make the active Photo Shoot scanner a device-local popup.

## 0.7.0 — Stability cleanup

- Consolidate inventory filtering, preserve barcode data and use camera EXIF capture times for automatic Photo Shoot routing.

These 0.7.x entries summarize the corresponding checked-in release commits; earlier 0.6.x history remains below.

## 0.6.12 — Forced thumbnail rebuild

- Add Photo Maintenance to Owner Account settings.
- Add a confirmed Rebuild Photo Thumbnails action that removes generated caches only.
- Advance every photo cache key so browsers immediately request rebuilt thumbnails.
- Preserve source photos, originals, edits, ordering and product assignments.

## 0.6.11 — Photo editing controls

- Place Rotate 90° directly beside Crop Photo in Manage Photos.
- Keep download, original and main-photo actions grouped separately.

## 0.6.10 — Existing-account photo edit fix

- Add the missing `photos.updated_at` migration to every account-specific inventory database.
- Prevent Rotate 90°, crop and reset from failing after the image file has already been changed.
- Restore immediate cache refresh for Manage Photos, product galleries and inventory thumbnails after an edit.

## 0.6.9 — Tenant-path rotation fix

- Fix the remaining Rotate 90° server error when replacing the completed temporary image through tenant-aware photo storage.
- Use the operating-system filesystem replacement operation supported by both normal paths and account-specific dynamic paths.

## 0.6.8 — Photo rotation crash fix

- Fix Rotate 90° returning an Internal Server Error by fully decoding the source before writing.
- Write rotated images to a temporary file and replace the original atomically, preventing the active source file from being truncated.
- Show a recoverable error message instead of a server-error page if an image format cannot be rotated.

## 0.6.7 — Non-destructive photo rotation

- Add a Rotate 90° button to Manage Photos.
- Rotate the displayed photo clockwise on every tap while preserving the original file for Reset to Original.
- Refresh full-size listing images, selector thumbnails and inventory card/table thumbnails immediately after crop, rotate or reset.
- Keep photo ordering and primary-photo selection unchanged during rotation.

## 0.6.6 — Photoshoot history viewer and safe deletion

- Open an ended shoot by tapping its Shoot number and show every scanned listed product with its assigned photo thumbnails.
- Separate unlisted barcodes into an Unmatched items section with held thumbnails and a barcode-prefilled Create Product action.
- Automatically attach held photos in capture order when the missing product is created.
- Add a deliberately protected Discard action for genuinely unwanted unmatched photos.
- Make the ENDED badge open a two-step delete confirmation requiring the exact shoot phrase and an explicit photo-preservation acknowledgement.
- Remove deleted shoots from Recent Shoots without deleting assigned product photos or unmatched photos waiting to be claimed.

## 0.6.5 — Photo-order repair cleanup

- Remove the one-time Repair Existing Photo Order button after existing Photoshoot imports have been corrected.
- Keep automatic oldest-to-newest ordering enabled for every new Photoshoot upload.

## 0.6.4 — Bandwidth-saving photo thumbnails

- Serve cached 480 px thumbnails in both inventory card and table views instead of downloading full-resolution photos.
- Serve separate 160 px thumbnail files in the product photo selector while keeping the main listing photo full resolution.
- Generate thumbnails automatically on first use for both existing and newly uploaded photos.
- Refresh cached thumbnails automatically after a source photo is cropped or otherwise changed.
- Preserve full-resolution originals for product detail viewing and downloads.
- Add the Photo Shoot page button that safely repairs existing timestamp-backed reversed photo groups.

## 0.3.9 — All product fields and toggle switches

- Show every Add/Edit Product field on the Inventory Fields settings page, not just recently added optional fields.
- Add proper on/off toggle switches for standard fields, built-in extras and custom fields.
- Allow Main colour, Secondary colour, Pattern, Price, Notes and Photos to be hidden per account.
- Keep Barcode and Item visible as locked-on required switches because the stock and physical-item model depends on them.
- Preserve existing values when a standard field is switched off, so hiding a field does not erase saved product data.
- Keep all field visibility settings inside the active tenant database.

## 0.3.8 — Owner Account repair and Inventory Fields navigation

- Fix Owner Account rendering when Authentik is not enabled and OIDC-only status data is unavailable.
- Add Inventory Fields directly to the More menu.

## 0.3.7 — Rename-safe updater migration

- Prepare the updater for the repository rename from `raes-bits-and-bobbins-stock` to `stock-take`.
- Keep using the current Git origin while the new repository name does not yet exist.
- Automatically switch Git origin to `https://github.com/adamrfreeman644/stock-take.git` as soon as the renamed repository becomes reachable.
- Run the origin migration before both update checks and update installs.
- Preserve all existing backup-first and persistent-volume safety behaviour.

## 0.3.6 — Barcode removal and complete table barcode listing

- Fix Remove Barcode so migrated legacy barcode values cannot recreate a deleted barcode on the next request.
- Clear stale legacy barcode/inventory references when an existing barcode is edited.
- Keep product available quantity and status synchronised after barcode removal.
- Change the inventory table from a single Example barcode column to a Barcodes column listing every physical-item barcode assigned to the product.
- Keep exact barcode search and existing card/table navigation behaviour.

## 0.3.5 — Dashboard recent products and cleaner navigation

- Move Photo Shoot from the primary hamburger list into the expandable More section.
- Keep the primary menu focused on Dashboard, Inventory, Add Product and Events / Pop-up Shops.
- Add a Recently Added Products section to the dashboard.
- Show the six newest non-archived products with photo, name, useful detail and price.
- Link each recent product directly to its product details page.
- Keep recent product queries inside the active tenant database so accounts remain isolated.

## 0.3.4 — Shorter navigation

- Keep the hamburger menu focused on day-to-day actions: Dashboard, Inventory, Add Product, Photo Shoot and Events / Pop-up Shops.
- Move less-used pages into a single expandable More section.
- Put Sales History, PayPal POS, Activity Log, Backups, Archive, Updates, Owner Account and Sign out under More.
- Keep the compact mobile styling and collapse More whenever the menu closes.

## 0.3.3 — Preserve persistent data mounts during updates

- Fix updater-triggered container recreation using the wrong host bind paths.
- Discover the real host path backing `/project` from Docker before recreating Inventory Manager.
- Pass that host path into Compose for data, photos, backups and updater-state mounts.
- Prevent updates from accidentally mounting host `/project/*` directories instead of the Unraid appdata directories.
- Preserve existing owner accounts and tenant inventory databases across updater rebuilds.

## 0.3.2 — Reliable update checks and compact menu

- Move GitHub version checking into the updater container instead of the web container.
- Store the latest detected version in shared updater state for the webpage to read locally.
- Make Check Again explicitly ask the updater service to fetch `origin/main`.
- Keep update installation backup-first and preserve all tenant data.
- Reduce the hamburger button and menu width, spacing and mobile row height.
- Hide menu descriptions on small screens so navigation stays compact.

## 0.3.1 — Per-account inventory fields

- Add account-specific optional inventory fields without changing the existing core field set.
- Add built-in optional fields for Board compatibility, Cost, Supplier, Manufacturer, Model / part number, Storage location, Condition and Reorder level.
- Keep all optional fields disabled by default so existing accounts retain their current layout.
- Add custom field creation with Text, Number, Money (£), Yes / No and Dropdown field types.
- Show enabled fields on Add Product, Edit Product, Duplicate Product and Product Detail views.
- Store field definitions and values inside each tenant's isolated inventory database.
- Allow custom fields to be deleted and built-in optional fields to be disabled without modifying the core product schema.

## 0.3.0 — Shared authentication architecture

- Add Authentik OpenID Connect authentication using Authorization Code flow with PKCE support.
- Keep sign-in in a popup window so the main Inventory Manager page remains in place.
- Map local tenants by immutable OIDC `sub`, with one-time legacy email linking and optional isolated auto-provisioning.
- Preserve existing tenant databases, photos, backups, settings and updater state non-destructively.
- Delegate password reset, recovery, MFA, passkeys and account disabling to Authentik; active OIDC accounts do not store local passwords.
- Fail protected access closed when Authentik is enabled but OIDC configuration is incomplete.
- Add non-secret authentication status information and OIDC-aware logout.
- Preserve the legacy local login only while `AUTH_ENABLED=false` for migration/rollback.
- Add automated authentication/tenant isolation checks and Compose validation.
