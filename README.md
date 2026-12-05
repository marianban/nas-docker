# NAS staging

This Compose project runs alongside `wm-setup`. Its Leona Foto data stays on the NAS during staging and after cutover. Cloudflare terminates HTTPS. Caddy serves the staging hosts over HTTP behind the tunnel.

| Staging host | Service | Live host for later cutover |
| --- | --- | --- |
| `staging.leonafoto.sk` | Leona Foto | `leonafoto.sk` |
| `www-staging.leonafoto.sk` | Redirect to Leona Foto | `www.leonafoto.sk` |
| `staging-demos.closure.sk` | Slick UI Demos | `demos.closure.sk` |
| `staging-umami.closure.sk` | Umami 3.5.1 | `umami.closure.sk` |

## Prepare the NAS

1. Copy `compose.yaml` and `Caddyfile` into the Container Manager project folder on the NAS. Copy `.env.example` into the same folder as `.env` and set permissions to `600`. Generate separate staging values for `AUTH_SECRET_KEY`, `REVALIDATE_SECRET`, `UMAMI_APP_SECRET`, and `UMAMI_DB_PASSWORD`. Keep the existing SMTP settings and mailbox in `CONTACT_US_TO`.
2. Use the existing NAS files under `/volume1/docker/leonafoto` if already populated. Otherwise, seed `data/dev.db` with a consistent SQLite snapshot from `wm-setup`, copy `users.json` into `data/`, and copy the matching gallery into `images/`. For an active SQLite database, use SQLite's backup command or an existing consistent backup. Give the group set in `DATA_GID` read/write access to the data and gallery directories and their files.
3. Use the `linux/amd64` image from Leona Foto's publish workflow that includes runtime configuration. Set `LEONAFOTO_IMAGE` in `.env` to that published release tag, such as `ghcr.io/marianban/leonafoto:0.0.42` if `0.0.42` is the release you tested. Put a reCAPTCHA v3 site key authorized for `staging.leonafoto.sk` and its matching secret in `RECAPTCHA_SITE_KEY` and `RECAPTCHA_SECRET_KEY`.

   To test analytics, register `staging.leonafoto.sk` in the fresh Umami instance, then set `LEONAFOTO_UMAMI_SCRIPT_URL` and `LEONAFOTO_UMAMI_WEBSITE_ID` in `.env`. Allow the browser to reach Umami's `/script.js` and `/api/send` without a Cloudflare Access login for this test.

4. Set `SLICK_UI_DEMOS_TAG` to a published AMD64 tag. Umami starts with an empty database. Restrict its staging hostname to your Cloudflare Access account before publishing its route, then change Umami's initial admin password. [Umami login documentation](https://docs.umami.is/docs/login)

## Connect the existing Cloudflare Tunnel

Set `CADDY_BIND_IP` to the NAS private IP reachable from the existing Cloudflare Compose project. Add a published application route for each staging hostname above with `http://<nas-private-ip>:8080` as its origin, using `CADDY_HTTP_PORT` if you choose a different port. Preserve the incoming Host header so Caddy can select the right service. [Cloudflare Tunnel setup](https://developers.cloudflare.com/tunnel/get-started/)

From the NAS Compose directory, validate the config and start Caddy and the backend you want to test first.

```sh
docker compose config --quiet
docker compose up -d caddy leonafoto
docker compose up -d slick-ui-demos
docker compose up -d umami
```

Check the HTTPS routes, the Leona Foto alias redirect, gallery images, and login. If you test uploads or deletes, use a disposable photo and remove it after testing. Gallery changes on the NAS carry through cutover. Check the demos at their existing paths and sign in to the fresh Umami instance. Leave contact form submissions out of the smoke test because they use the live mailbox.

## Cut over one service at a time

For Leona Foto, copy `.env.leonafoto-production.example` to `.env.leonafoto-production` and set permissions to `600`. Fill in the production reCAPTCHA key and matching secret, and set the intended Umami settings. Both environments use `LEONAFOTO_IMAGE` from `.env` and share the fixed mounts under `/volume1/docker/leonafoto`. If the gallery changed on `wm-setup` after the NAS was seeded, reconcile those changes before moving the route.

```sh
docker compose --env-file .env --env-file .env.leonafoto-production config --quiet
docker compose --env-file .env --env-file .env.leonafoto-production up -d caddy leonafoto
```

Move only Leona Foto's Cloudflare routes and verify them before moving the next service. Keep passing both env files for subsequent Compose updates. To cut over either of the other services, set only its `*_HOST` value to the live hostname and recreate Caddy with the same env files. Keep the old origins available during verification so you can point a route back if needed.
