# Open Podcast Studio Wiki

This wiki covers installation, recording, administration, optional live calls and production operations. Docker is the preferred deployment route; this documentation targets the 1.0.0 code package. Check the repository changelog when moving to a later release.

## Start here

- [Installation and Quickstart](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Installation-and-Quickstart)
- [Admin Guide](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Admin-Guide)
- [Recording Workflow](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Recording-Workflow)
- [Live Calls: MiroTalk and Jitsi](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Live-Calls:-MiroTalk-and-Jitsi)
- [OIDC with Authelia](https://github.com/floriandvv/Open-Podcast-Studio/wiki/OIDC-Authelia-Example)
- [Deployment and Operations](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Deployment-and-Operations)

## Recording model

Guests record separate tracks in their browsers. The application uploads chunks to the Open Podcast server and finalizes each guest track independently. A session MP3 mixdown is available for listening; optional video output depends on the selected profile, browser and installed FFmpeg codecs.

Live calls are optional. A call provider handles its own call media and is separate from the guest-track recording/upload pipeline.

## Important

This is a functional development build. Use HTTPS for remote recording, set distinct strong credentials, keep runtime data persistent and private, and test backups and restoration. Review consent, retention and the privacy terms of any call provider before inviting guests.
