## Before the session

1. Sign in as Host or Admin and open/create the room.
2. Create guest invitation links and send each link privately.
3. Check the selected recording profile, consent text, retention settings and available storage.
4. If using a live call, select a provider and configure it first; see \[\[Live Calls: MiroTalk and Jitsi\]\].

## Guest setup

Guests open their token link, review and accept the configured consent text, enter a display name and grant the requested browser permissions. They select a microphone and, for video sessions, a camera. The application verifies the active media track and can report device loss or switching problems.

The Host lobby can show guests before they finish joining. Where readiness confirmation is enabled, wait for the required guests before starting.

## Start, mark and stop

The Host controls the recording centrally. Guests record in their browsers and send chunks to the server. Each guest's recording remains a separate track; a live-call provider is not used as the recording source.

During a session, Hosts can add markers such as `ad`, `cut_in` and `cut_out`, add notes, and monitor audio levels and clipping indicators. The video portrait/rotation controls affect the preview layout, not the recorded video format.

Stop the recording from the Host panel and allow uploads/finalization to finish before closing the session or restarting the server.

## Outputs

Depending on profile and session type, finalized outputs can include:

- A separate WAV file for each guest's audio track
- A session MP3 mixdown for preview/listening
- An optional video file for video sessions
- Session metadata, markers, quality information and diagnostic events

The session catalog shows lifecycle and finalization state. A session with missing chunks, an interrupted client or failed processing may be incomplete; check its status and diagnostics before export or publication.

## Troubleshooting checklist

- **No microphone/camera:** confirm browser permission and selected device; reload after device changes if needed.
- **Uploads delayed:** check network, disk space and Admin upload policy. A call may intentionally pause or throttle uploads.
- **No final file:** inspect missing-chunk/finalization state, logs and FFmpeg/codec availability.
- **Video looks distorted:** camera capture may negotiate a lower/other mode than the output profile. The preview layout does not change the recorded aspect ratio; test the profile and source camera together.

