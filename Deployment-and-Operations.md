# Deployment and Operations

## Preferred deployment: Docker Compose

Use the repository `docker-compose.yml` with the public image `ghcr.io/floriandvv/openpodcast:latest`. Compose pulls the published image, runs it as the unprivileged `podcast` user (UID `10001`) and persists state at `/data`. Ensure the host directory is writable by UID `10001`. The first-start Admin password is printed to the service logs. See [Installation and Quickstart](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Installation-and-Quickstart) for the minimal `.env`, volume permissions and startup commands. The `latest` tag is mutable; use an explicit tag or digest when reproducibility is required.

## Persistent data and backups

Set `DATA_DIR` to a writable persistent location outside the public application directory where possible. It contains authentication/configuration data, session secrets, databases, uploads and generated media. Preserve it across restarts and container replacements. Back up the full data directory and test restoration.

Runtime data includes files such as `session_secret`, `auth.json`, `config.json`, `tokens.db`, `studio.sqlite3`, `uploads/`, `mixdowns/` and managed branding assets. Guest diagnostic logs are stored in `tokens.db`; include that database in backups and use the application's retention controls rather than deleting database rows manually.

Keep `.env`, credentials, private keys, runtime data and backups out of version control and web-served directories. Replacing `session_secret` invalidates existing sessions.

## HTTPS reverse proxy

Terminate TLS at a reverse proxy and forward HTTP and WebSocket traffic to the application. The app listens on port `8000` by default. Keep the application port private.

The proxy should forward WebSocket upgrade headers, allow request bodies large enough for recording chunks, use suitable read/send timeouts and redirect HTTP to HTTPS. HTTPS is generally required for remote browser microphone and camera access.

## Origin and production settings

For production deployments, configure `STUDIO_PRODUCTION=1` and set `STUDIO_ALLOWED_ORIGINS` to the exact browser-facing origins, including scheme and any non-standard port. An origin contains no path and no trailing slash. Configure the reverse proxy so the application receives the correct HTTPS/WSS context.

An origin allowlist complements authentication and HTTPS; it does not replace them. Use the minimal `.env` examples in [Installation and Quickstart](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Installation-and-Quickstart) and the provider-specific examples in [Live Calls: MiroTalk and Jitsi](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Live-Calls:-MiroTalk-and-Jitsi).

## Security checklist

- Replace all sample/default passwords before external access.
- Use HTTPS, a restrictive firewall and a dedicated application origin.
- Protect `.env`, session secrets, provider keys and data backups.
- Keep provider credentials server-side.
- Limit invitation links to intended recipients; review consent and retention settings.
- Monitor disk space, failed uploads, incomplete sessions and backup jobs.
- Test browser, FFmpeg and codec compatibility after application or provider upgrades.

## Storage, retention and cleanup

Review Admin retention settings before enabling automatic deletion. A zero value disables the corresponding cleanup policy where supported. Keep an independent backup for any files that must outlive the configured retention period. Archived-room behavior follows the lifecycle rules in the application.

Version 1.0.3 and later correct guest-log cleanup to operate on the database where guest logs are stored. Use a current release before relying on automatic log cleanup.

## Known limitations

- Some live room state is in memory and does not survive a server restart.
- Browser permissions, camera modes, codecs and device-change behavior vary.
- FFmpeg and installed codecs determine whether media finalization succeeds.
- Live-call behavior and remote room closure depend on provider configuration.
- An additional Host instance can be read-only while another Host holds room control.
