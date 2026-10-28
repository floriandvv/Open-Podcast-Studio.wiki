## Persistent data

Set `DATA_DIR` to a writable persistent location outside the public application directory where possible. It contains the session secret, authentication/configuration data, SQLite database, uploads, recordings, mixdowns and managed branding assets. Back up the full data directory and test restoration.

Typical runtime items include:

- `session_secret`, `auth.json`, `config.json`
- `tokens.db`
- `uploads/` for chunks and finalized tracks
- `mixdowns/` and `branding/`

Keep runtime data, `.env`, provider credentials and private keys out of version control and web-served directories. Preserve `session_secret` across restarts; replacing it invalidates existing sessions.

## HTTPS reverse proxy

Use a reverse proxy to terminate TLS and forward both HTTP and WebSocket traffic. The application listens on port `8000` by default. Set adequate body-size and request timeouts for large media uploads, disable proxy buffering for streaming where appropriate, and restrict direct access to the application port.

Example Nginx essentials:

```nginx
server {
    listen 443 ssl http2;
    server_name podcast.example.com;

    client_max_body_size 2G;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_buffering off;
    }
}
```

Configure certificate paths and HTTP-to-HTTPS redirection for your environment. Validate the proxy configuration before reloading it.

## Security checklist

- Replace all development/default passwords before external access.
- Use HTTPS, a restrictive firewall and a dedicated application origin.
- Protect `.env`, session secrets, provider keys and data backups.
- Keep MiroTalk/Jitsi credentials on the server, never in browser code.
- Restrict guest links to intended recipients and review retention/consent text.
- Monitor free disk space, failed uploads, incomplete sessions and backups.
- Update the application and providers; test browser, codec and FFmpeg compatibility.

Admin/Host sessions use signed cookies and passwords are stored as bcrypt hashes. Guest access uses token links. Role checks protect recording downloads and exports.

## Application origin and production mode

`STUDIO_PRODUCTION` is enabled only when its value is exactly `1`.

- **`STUDIO_PRODUCTION=0`:** The middleware does not require HTTPS/WSS. If `STUDIO_ALLOWED_ORIGINS` is set, it still rejects requests whose `Origin` header is not on that list. If the list is empty, it falls back to the request's scheme and `Host`, which allows same-origin requests and rejects a different browser origin when one is sent.
- **`STUDIO_PRODUCTION=1`:** Every HTTP/WebSocket request must reach the app as HTTPS/WSS. A non-HTTPS request is rejected with `426`. A non-empty `STUDIO_ALLOWED_ORIGINS` is also mandatory; with an empty list, requests are denied (`503` after earlier checks, or `403` if an `Origin` already mismatches). Requests with an `Origin` outside the configured list are rejected with `403` (WebSockets are closed).

Set `STUDIO_ALLOWED_ORIGINS` to the exact browser-facing origins, separated by commas, for example:

```dotenv
STUDIO_PRODUCTION=1
STUDIO_ALLOWED_ORIGINS=https://podcast.example.org,https://studio.example.org:8443
```

An origin is only scheme, hostname and optional port: no path, and no trailing slash. Match the URL guests actually use, including a non-standard port. Do not add spaces around commas; the current parser compares entries literally. In mode `0`, a configured allowlist is still enforced; setting `0` does **not** turn off origin checking. This middleware guard complements authentication and HTTPS deployment; it does not replace them.

## Storage, retention and cleanup

The Admin panel controls cleanup/retention settings for recordings and diagnostic data. Review the policy before enabling automatic deletion. Archived rooms are excluded from automatic deletion under the lifecycle rules described by the application. Keep independent backups if files must be retained longer than the configured period.

## Known limitations

- Some live room state is in memory and does not survive a server restart.
- Browser permissions, camera modes, codecs and device-change behavior vary.
- FFmpeg and its installed codecs determine whether media finalization succeeds.
- Live-call behavior and remote room closure depend on the selected provider and its configuration.
- Additional Host instances may be read-only while another Host holds control.

