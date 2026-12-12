# Cluenaut API

OpenAPI 3.1 specification for the [Cluenaut](https://cluenaut.com) client API.

See [openapi.yaml](openapi.yaml) for the full contract.

## Overview

Clients link a device to a user's Cluenaut account via OAuth 2.0 Authorization Code + PKCE in the system browser, then upload game screenshots as single-frame lossy WebP images.

### Authentication

1. Open `GET /devices/authorize` in the user's system browser with:
   - `response_type=code`
   - `client_id=cluenaut-tray` *(currently the only accepted `client_id`, including for third-party clients)*
   - `redirect_uri=http://127.0.0.1:<port>/callback` *(loopback listener on a dynamic port)*
   - `code_challenge` & `code_challenge_method=S256`
   - `state` & `device_name`
2. Exchange the returned `code` at `POST /api/token` (form-encoded) for a Bearer `access_token` (prefixed with `gc_`).
3. Send `Authorization: Bearer <token>` on all subsequent requests (`GET /api/me`, `POST /api/notes`, `DELETE /api/token`).

### Uploads & Limits

- **Image format:** Single-frame lossy WebP (`image/webp`), respecting `upload_options.max_pixels` and `upload_options.max_file_size` returned by `POST /api/token` and `GET /api/me`.
- **Idempotency:** Each upload includes a client-generated UUID `capture_id` (unique per user), making retries safe (`200` if already uploaded, `201` if newly created).
- **Rate limits & quota:** `POST /api/notes` allows 30 uploads per hour per device (`429` with `Retry-After` and `retry_after`), and enforces account tier limits (`507` when full).
- **`latest_app_version`:** Returned by `POST /api/token` and `GET /api/me` for the official Windows tray app; other clients can ignore it.

## Note on Sync

`openapi.yaml` in this repository is mirrored automatically from `Cluenaut/cluenaut-web` whenever the API specification changes.
