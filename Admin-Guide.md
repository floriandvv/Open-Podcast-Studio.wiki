The Admin panel manages the instance-wide configuration and the recording catalog. Keep recording setup, live-call provider settings and security credentials separate: only public provider URLs belong in the Admin form; provider secrets stay on the server.

## Main administration tasks

### Rooms, guest links and access

Create and manage rooms, issue guest invitation tokens, and set guest-facing options such as locale and branding preset. Share invitation links only with the intended guests. Roles are separated:

- **Admin:** configuration, diagnostics, exports and Host studio
- **Host:** room entry and Host studio, without Admin access
- **Guest:** token-based recorder and optional live call

### Recording profiles

Create/select profiles for audio quality, sample rate, channels, bitrates, chunk length, maximum duration, video codec and video dimensions. Audio-only recording is supported. Video dimensions describe the requested recording canvas; the browser and camera determine the actual camera input mode.

Review profile limits and test the complete output pipeline on the browsers and devices used by guests. FFmpeg and available codecs affect server-side finalization.

### Upload policy

The Admin upload controls are independent of the call provider. Choose whether uploads are paused, rate-limited or unlimited during a call; configure a rate cap and recovery threshold; and decide whether uploads pause during recording. These controls manage guest uploads, not the live call's media bandwidth.

### Live-call provider

In the live-call settings, choose among disabled, public Jitsi, self-hosted Jitsi, JaaS and MiroTalk SFU. Configure the provider's public HTTPS origin or App ID as applicable. Do not put API keys, passwords or private keys in the URL field. See [[Live Calls: MiroTalk and Jitsi]].

For JaaS, the Admin panel separates provider configuration from operational usage information. Usage/status reporting depends on the configured provider or webhook data being available.

### Recording history and exports

The session catalog groups recordings by session and guest track. Use status filters and diagnostics to distinguish active, finalized, incomplete, archived or otherwise unavailable outputs. Hosts can preview session MP3 mixdowns. Admin exports include individual guest WAV tracks and ZIP exports, according to the application's role checks.

The available output depends on the configured profile and whether finalization completed successfully. Review quality/status information before treating a session as complete.

### Diagnostics and lifecycle

Use the dashboard and diagnostics to review storage/health indicators, session state, guest logs and clipping events. Cleanup and retention settings can remove old recordings and diagnostic data; archived rooms are excluded from automatic deletion according to the configured lifecycle rules. Confirm backup and retention policy before enabling cleanup.

### Branding and localization

Configure the global theme, colors, logo/favicon assets and the German/English interface. Rooms may use a guest-facing branding preset and locale without changing the global Admin/Host theme. Review both consent-language versions whenever consent text changes.

## Safe change procedure

Before changing provider, profile or storage settings:

1. Stop active recordings and end active calls.
2. Save the configuration and confirm the status in Admin.
3. Reload already-open guest pages if provider or embedding/security settings changed.
4. Run a short test call and recording before a production session.

Do not rotate or delete persistent secrets casually; changing the session-signing secret invalidates existing sessions.
