# Installation and Quickstart

## Recommended: Docker Compose

Docker Compose with the public GitHub Container Registry image is the preferred deployment route. The bundled `docker-compose.yml` uses `ghcr.io/floriandvv/openpodcast:latest`; no local build is required. The image includes FFmpeg, runs as the non-root `podcast` user (UID `10001`) and stores mutable state in `/data`.

Keep `docker-compose.yml` and `.env` together. Use this Compose configuration:

```yaml
services:
  openpodcast:
    image: ghcr.io/floriandvv/openpodcast:latest
    pull_policy: always
    container_name: openpodcast
    restart: unless-stopped
    env_file:
      - .env
    environment:
      DATA_DIR: /data
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - ./data:/data
```

For a production deployment behind an HTTPS reverse proxy, create this minimal `.env`:

```dotenv
DATA_DIR=/data
STUDIO_PRODUCTION=1
STUDIO_ALLOWED_ORIGINS=https://podcast.example.org
```

Replace the example origin with the exact public browser-facing origin, including scheme and any non-standard port. Do not add a path, trailing slash or spaces around comma-separated origins. For local-only testing without HTTPS, set `STUDIO_PRODUCTION=0` and do not expose the service publicly.

Create persistent storage and grant it to the image's UID `10001`:

```bash
mkdir -p ./data
sudo chown 10001:10001 ./data
sudo chmod 700 ./data
```

Start or update the service from the directory containing the Compose file and `.env`:

```bash
docker compose pull
docker compose up -d
docker compose logs openpodcast
```

On first startup, Open Podcast creates a random one-time Admin password and prints it to the container log. Sign in as username `admin`, save the password and change it in Admin. The Host account has no password until one is set in Admin. There are no `DEFAULT_ADMIN_PASSWORD` or `DEFAULT_HOST_PASSWORD` variables in this release.

The application generates `session_secret` in `/data` if `SESSION_SECRET` is not set. Persist and back up the full data directory. Do not rotate or regenerate the secret on container restarts; it protects sessions and encrypted authentication data.

## Traefik reverse-proxy example

If Traefik routes to the OpenPodcast container through Docker, add these labels to the OpenPodcast service in `docker-compose.yml`. Replace `podcast.XXX.de` with the public hostname. The certificate resolver name `le` must match the resolver configured in Traefik.

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.openpodcast.rule=Host(`podcast.example.org`)"
  - "traefik.http.routers.openpodcast.entrypoints=websecure"
  - "traefik.http.routers.openpodcast.tls=true"
  - "traefik.http.routers.openpodcast.tls.certresolver=le"
```

Ensure Traefik and OpenPodcast share a Docker network. Configure `FORWARDED_ALLOW_IPS` in OpenPodcast to trust the actual Traefik peer IP or the trusted Docker network CIDR; see [Deployment and Operations](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Deployment-and-Operations) for the forwarded-header guidance.

## Requirements

- Docker Engine and Docker Compose v2 for the recommended setup
- For local Python: Python 3.10 or newer
- FFmpeg and `ffprobe`; the Docker image installs FFmpeg
- A current browser supporting `MediaRecorder`, `getUserMedia` and WebSockets

## Alternative: local Python

From the repository root, create and activate a virtual environment, install the dependencies from `requirements.txt`, and run `python server.py`. The default listener is port `8000`. First-run Admin credentials are printed once to the server console.

## First setup checklist

1. Persist and back up `/data`.
2. Retrieve and change the one-time Admin password; set a Host password in Admin.
3. Configure rooms, consent text, recording profiles, upload policy and retention.
4. Configure HTTPS and exact allowed browser origins before inviting remote guests.
5. Test a short session, individual track finalization, MP3 mixdown and backup restoration.
6. Configure a live-call provider only if needed. Calls are optional and are not required for recording.
