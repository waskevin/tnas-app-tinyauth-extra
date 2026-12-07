# Tinyauth for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/tinyauthapp/tinyauth
- Image: `ghcr.io/steveiliop56/tinyauth:v3.0.0`
- Container port: 3000
- Required runtime settings: `SECRET` (32 characters), `APP_URL`, and a
  bcrypt-formatted `USERS` entry. Do not commit these values.
- The Docker Socket and host networking are intentionally not used; standalone
  HTTP authentication mode is packaged.
- Real NAS evidence: `publish/extra100-tinyauth-runtime-retry4-20261203.json`
- Submission status: offline_only_not_submitted
- App IDs: `tinyauth-extra-tnas`, `tinyauth-extra-tnas-arm64`
- Package version: `1.0.1`
