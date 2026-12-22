# Admin Guide

The Admin panel manages instance-wide settings, access, rooms and the recording catalog. Keep public provider addresses separate from API keys, passwords and private keys; secrets belong on the server.

## Roles and sign-in

- **Admin:** instance configuration, diagnostics, exports and Host studio.
- **Host:** room entry and Host studio without Admin access.
- **Guest:** token-based access to the recorder and, when enabled, the live call.

Depending on the configured authentication mode, sign-in can use local credentials or an OIDC provider. Protect the Admin account and review identity-provider group/role mapping before enabling external access.

For a working Authelia configuration, see [OIDC with Authelia](https://github.com/floriandvv/Open-Podcast-Studio/wiki/OIDC-Authelia-Example). Keep local sign-in enabled until an OIDC Admin login has been tested.

## Rooms and guest links

Create or select a room, issue guest invitation tokens and configure guest-facing consent, locale and branding options. Share invitation links only with their intended recipients. Revoke links that are no longer needed.

## Recording profiles and upload policy

Use recording profiles to set audio quality, sample rate, channels, bitrate, chunk size and maximum duration, along with video settings where supported. Test the chosen profile on the browsers and devices guests will use; browser capture capabilities and FFmpeg codecs affect the final output.

Upload controls are independent of the call provider. They can govern upload pausing or rate limits during calls/recording; they do not limit the provider's live-call media bandwidth.

## Session history and exports

The session catalog groups a recording session and its guest tracks, with lifecycle and finalization status. Hosts can preview session MP3 mixdowns. Admin exports can include individual WAV tracks and session or room archives, subject to role checks and successful finalization.

Review status and diagnostics before treating an incomplete session as ready to publish.

## Diagnostics, cleanup and branding

Use health indicators and diagnostics to review storage, session state, guest logs, upload/finalization issues and clipping events. Configure retention only after confirming the backup policy. Cleanup can permanently remove data when its retention period expires; archived rooms follow the application's exclusion rules.

Global branding and locale settings can be combined with room-level guest branding and locale. Review both language versions of consent text whenever it changes.

## Safe change procedure

1. Stop active recordings and end active calls.
2. Save the settings and verify the resulting status in Admin.
3. Reload already-open guest pages after provider or embedding/security changes.
4. Run a short test call and recording before production use.

Do not casually rotate or delete persistent secrets. Replacing the session-signing secret invalidates existing sessions.
