# Recording Workflow

## Before the session

1. Sign in as Host or Admin and open or create the room.
2. Create guest invitation links and send each privately.
3. Confirm the recording profile, consent text, retention policy and available storage.
4. If using a live call, configure the provider first. See [Live Calls: MiroTalk and Jitsi](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Live-Calls:-MiroTalk-and-Jitsi).

## Guest setup

Guests open their invitation link, review the configured consent text, enter a display name and grant the requested browser permissions. They select a microphone and, for video sessions, a camera. Check the active device and levels before recording.

The Host lobby can show guests while they are joining. Wait for required guests to be ready before starting.

## Start, mark and stop

The Host controls recording centrally. Guests capture their own tracks in the browser and upload chunks to the Open Podcast server. Each guest remains a separate track; a live-call provider is not the recording source.

During a session, Hosts can add markers such as `ad`, `cut_in` and `cut_out`, add notes and monitor audio levels and clipping indicators. Preview rotation/layout settings do not guarantee a particular recorded camera mode or aspect ratio.

Stop recording from the Host panel and allow uploads and finalization to finish before closing the session or restarting the server.

## Outputs

Depending on the profile and session type, finalized outputs can include a separate WAV for each guest audio track, a session MP3 mixdown, optional video output, session metadata, markers and quality/finalization diagnostics.

Check the session catalog before export. Missing chunks, a disconnected client or failed processing can leave a session incomplete.

## Troubleshooting checklist

- **No microphone/camera:** check browser permission and the selected device; reconnect or reload after device changes if needed.
- **Uploads delayed:** check network, free disk space and Admin upload policy. Upload throttling may be intentional.
- **No final file:** inspect chunk/finalization state and server logs; confirm FFmpeg and required codecs are installed.
- **Unexpected video framing:** camera capture may negotiate a different mode from the requested output profile. Test source camera and profile together.
