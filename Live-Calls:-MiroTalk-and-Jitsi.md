# Live Calls: MiroTalk and Jitsi

Live calls are optional and separate from Open Podcast's browser recording/upload pipeline. The Host controls call mode but does not join the guest call. Call audio/video is processed by the selected provider; it does not replace the separate guest recording tracks.

## How to read the examples

Select the provider in Admin. The `.env` examples below provide server-side credentials or integration settings; they do not select the provider mode. Do not combine examples. Start with the common Docker `.env` from [Installation and Quickstart](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Installation-and-Quickstart), then add only the variables for the selected provider.

The Host's call modes `off`, `audio` and `video` are runtime controls and are not `.env` settings. When the provider is disabled in Admin, the Host call control is hidden.

Provider-specific variables are loaded from `.env` by Compose. After changing provider settings in `.env`, apply them by recreating the service with `docker compose up -d`.

## Off

Select **Off** in Admin. No call-provider variables are needed:

```dotenv
# No CALL_PROVIDER_* variables required.
```

## Public Jitsi

Select **Public Jitsi** in Admin and set its public HTTPS URL there (for example `https://meet.jit.si`). No Jitsi secret is required for public Jitsi:

```dotenv
# No CALL_PROVIDER_* variables required for public Jitsi.
```

Use a trusted public Jitsi service and review its privacy and service terms.

## Self-hosted Jitsi

Select **Self-hosted Jitsi** in Admin. Set the same HTTPS origin in Admin and in `CALL_PROVIDER_URL`. The lifecycle endpoint and shared control key are required for this integration to be considered ready. Use secrets of at least 32 characters and keep the endpoint free of embedded credentials.

```dotenv
CALL_PROVIDER_URL=https://meet.example.org
CALL_PROVIDER_APP_ID=openpodcast
CALL_PROVIDER_APP_SECRET=replace-with-a-long-random-jwt-secret
CALL_PROVIDER_CONTROL_URL=https://lifecycle.example.org/api/calls/close
CALL_PROVIDER_CONTROL_KEY=replace-with-a-different-long-random-key
```

Configure the Jitsi JWT issuer/secret to match the server settings. `CALL_PROVIDER_CONTROL_URL` must be HTTPS and point to the deployed lifecycle handler. The supplied Prosody/MUC lifecycle module is optional and must be configured on the Jitsi server; remote closure is not verified merely because the Host stopped the call.

## JaaS / 8x8

Select **JaaS** in Admin and enter the JaaS App ID. The App ID must match the prefix of `CALL_PROVIDER_KEY_ID`. Mount the private key into the container as a read-only secret file and ensure UID `10001` can read it.

```dotenv
CALL_PROVIDER_APP_ID=vpaas-magic-cookie-exampleapp
CALL_PROVIDER_KEY_ID=vpaas-magic-cookie-exampleapp/replace-with-key-id
CALL_PROVIDER_PRIVATE_KEY_FILE=/run/secrets/jaas-private-key.pem
CALL_PROVIDER_TOKEN_TTL_SECONDS=120
```

Use either `CALL_PROVIDER_PRIVATE_KEY_FILE` or `CALL_PROVIDER_PRIVATE_KEY`, never both. The private key remains on the server. Token lifetime must be between 30 and 300 seconds; `120` is the default. Do not add the optional usage API variables unless you have a provider-confirmed HTTPS endpoint and matching response-field paths.

## MiroTalk SFU

Select **MiroTalk SFU** in Admin and set its HTTPS origin. Without REST credentials, direct guest join works and no provider-specific `.env` variables are required:

```dotenv
# Direct join only: no CALL_PROVIDER_* variables required.
```

For the optional MiroTalk REST integration, `CALL_PROVIDER_URL` must exactly match the origin saved in Admin:

```dotenv
CALL_PROVIDER_URL=https://meet.example.org
CALL_PROVIDER_API_KEY=replace-with-the-server-side-api-key
```

If the MiroTalk deployment also requires its own username/password, add both:

```dotenv
CALL_PROVIDER_USERNAME=replace-with-mirotalk-user
CALL_PROVIDER_PASSWORD=replace-with-mirotalk-password
```

Keep these credentials only in the server's environment file or secret store. With REST credentials, the server can validate join responses and request remote room closure. Without them, guests disconnect locally; do not claim verified remote room destruction.

## Privacy and operations

The provider processes call media independently. Review its privacy terms, hosting region, access controls and retention behavior. Open Podcast guest-track recordings are uploaded to the configured Open Podcast server and follow its own consent and retention settings. End active calls and stop recordings before changing saved provider settings; reload already-open guest pages after provider or embedding/security changes.
