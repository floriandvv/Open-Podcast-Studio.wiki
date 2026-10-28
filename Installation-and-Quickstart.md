## Requirements

- Python 3.10 or newer
- FFmpeg and `ffprobe` available on `PATH`
- FFmpeg with an MP3 encoder such as `libmp3lame`
- A modern browser with `MediaRecorder`, `getUserMedia`, WebSockets and microphone/camera permissions

Check MP3 encoder availability:

```bash
ffmpeg -hide_banner -encoders | grep -i mp3
```

## Install Python dependencies

From the project root:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Configure the first run

Copy `example.env` to `.env` and set a persistent, writable data directory plus distinct secure initial passwords:

```dotenv
DATA_DIR=/srv/open-podcast-data
DEFAULT_ADMIN_PASSWORD=replace-with-a-strong-admin-password
DEFAULT_HOST_PASSWORD=replace-with-a-different-host-password
# SESSION_SECRET=  # optional; generated and persisted in DATA_DIR if omitted
```

Keep `DATA_DIR` outside the public application directory where possible. It contains authentication/configuration data, tokens, recordings and generated media. Back it up and preserve it across restarts or container replacements.

On first startup, the application creates a persistent `session_secret` unless `SESSION_SECRET` is explicitly set. Existing bcrypt password hashes are stored in `auth.json`; changing the initial password variables later does not update those hashes. Change credentials through the supported Admin workflow.

Never commit `.env`, `session_secret`, `auth.json`, `config.json`, `tokens.db`, private keys, API keys or recordings.

## Start the server

```bash
python server.py
```

The default listener is port `8000`. Open `http://localhost:8000/` for a local setup. For a network deployment, put the app behind HTTPS and configure the reverse proxy for WebSockets; see \[\[Deployment and Operations\]\].

On a fresh data directory, each password variable independently falls back to `CHANGEME!` if it is not set. If both are unset, the Admin and Host passwords are therefore identical; login checks Admin first, so that password signs in as Admin. If you copy `example.env`, replace both sample values with different strong passwords **before the first startup**. The first startup hashes the passwords into `auth.json`; changing the environment variables later does not change existing credentials. Use the Admin panel to change passwords after initialization. Never expose an instance while a default or sample password is active.

## First setup checklist

1. Confirm the Admin and Host passwords are different and secure.
2. Confirm `DATA_DIR` is persistent and writable.
3. Configure storage, retention, consent text, recording profiles and upload policy in Admin.
4. Set up HTTPS before inviting remote guests.
5. Test a short session, individual track finalization, mixdown and backup/restore.
6. Configure a live-call provider only if needed. MiroTalk and Jitsi are optional and are not required for recording.

