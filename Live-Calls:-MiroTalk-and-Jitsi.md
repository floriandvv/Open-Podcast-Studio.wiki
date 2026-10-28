Live calls are optional and separate from Open Podcast's browser recording/upload pipeline. The host does not join the call. Guests join the selected provider in an embedded call view; changing call mode does not create or stop a recording.

## Provider selection

In Admin, open the live-call provider settings and choose one of the available modes: off, public Jitsi, self-hosted Jitsi, JaaS or MiroTalk SFU. Finish active calls and recordings before changing saved provider settings. Reload guest pages after changing provider or embedding/security configuration.

The Host call control cycles through off, audio and audio-plus-video. Audio mode does not request camera access for the embedded call. Guests may still use the provider's own mute/leave controls.

## MiroTalk SFU

MiroTalk is supported alongside the existing Jitsi options; it does not replace them. The Admin panel stores the MiroTalk HTTPS origin (for example `https://meet.example.org`, without a path). Use an HTTPS SFU and configure its embedding/origin restrictions to allow the Open Podcast site origin.

Without REST credentials, Open Podcast creates a direct `/join` URL and the first guest can open/create the selected MiroTalk room. MiroTalk API credentials are optional and belong only in the Open Podcast server environment:

```dotenv
MIROTALK_URL=https://meet.example.org
MIROTALK_API_KEY=server-side-api-key
```

`MIROTALK_URL` must match the origin saved in Admin. If MiroTalk requires its own user authentication or host protection, configure both of these server-side as well:

```dotenv
MIROTALK_USERNAME=configured-mirotalk-user
MIROTALK_PASSWORD=configured-mirotalk-password
```

Restart Open Podcast after changing environment variables. Never place these credentials in client JavaScript, a public URL, screenshots or version control. When the REST API is configured, the server validates the provider's join response and can request remote room closure. Without REST credentials, guests disconnect locally; do not describe that as verified remote room destruction.

### Optional minimal MiroTalk interface

The supplied `mirotalk-podcast-config.js` is an optional MiroTalk SFU configuration profile. Apply it only to a dedicated SFU instance: it changes controls for all rooms on that instance. It hides unrelated features such as chat, whiteboard, screen sharing and recording controls while retaining the call and device controls.

Follow MiroTalk's current SFU integration documentation and verify the config schema against the installed SFU version before applying it. A restricted UI is not an authorization boundary; enforce access on the SFU itself.

## Jitsi and JaaS

Existing Jitsi options remain available:

- **Public Jitsi:** configure the provider URL in Admin or through the deployment environment.
- **Self-hosted Jitsi:** configure the domain, JWT signing secret and authenticated lifecycle callback on the server. Install the supplied Prosody/MUC lifecycle module according to the deployment guide if verified remote room closure is required.
- **JaaS / 8x8:** select JaaS in Admin and enter the public App ID. Keep the API key ID and RSA private key on the server; use a protected key file where possible. Configure token lifetime and restart after environment changes.

For exact Jitsi/JaaS variable names, see `example.env` and the project's deployment configuration. Do not reuse Jitsi credentials for MiroTalk or expose any provider secret to guests.

## Privacy and operations

The live-call provider processes call media independently. Review the provider's privacy terms, hosting region, access controls and retention behavior. Open Podcast's separate guest-track recordings are uploaded to the configured Open Podcast server and follow its own consent and retention settings.
