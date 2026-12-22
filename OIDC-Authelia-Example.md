# OIDC with Authelia (example)

This page shows one example of configuring Open Podcast Studio to use Authelia as its OpenID Connect provider. Replace all example domains, client IDs, group names and secrets with your own values. The client-secret hash shown below is a placeholder, not a usable credential.

Authelia's OIDC provider is documented as a beta feature; check its current documentation for version-specific configuration details 【Authelia OIDC clients】(https://www.authelia.com/configuration/identity-providers/openid-connect/clients/) 【Authelia OIDC provider】(https://www.authelia.com/configuration/identity-providers/openid-connect/provider/).

## Values used in this example

- OpenPodcast URL: `https://podcast.example.com`
- Authelia issuer: `https://auth.example.com`
- OIDC client ID: `openpodcast`
- Authelia group for OpenPodcast Admins: `openpodcast-admin`
- Callback URI: `https://podcast.example.com/auth/oidc/callback`

The callback URI must match exactly in both Authelia and OpenPodcast, including HTTPS, hostname, path and letter case. OpenPodcast expects the issuer URL itself; it performs discovery by appending `/.well-known/openid-configuration`. Do not enter the authorization endpoint or the discovery URL as the issuer.

## 1. Create a client secret

Generate a unique, high-entropy secret and keep the original value in a password manager. Authelia stores a hash in its configuration, while OpenPodcast needs the original secret.

Generate the hash with Authelia's CLI and follow its prompt:

```bash
authelia crypto hash generate pbkdf2 --variant sha512
```

The CLI command is documented by Authelia 【PBKDF2 hash command】(https://www.authelia.com/reference/cli/authelia/authelia_crypto_hash_generate_pbkdf2/).

## 2. Register the client in Authelia

Add a client under `identity_providers.oidc.clients` in Authelia's configuration. The `client_secret` value must be the generated hash. Use the same original secret later in the OpenPodcast Admin form.

```yaml
identity_providers:
  oidc:
    clients:
      - client_id: openpodcast
        client_name: OpenPodcast Studio
        client_secret: "$pbkdf2-sha512$REPLACE_WITH_AUTHELIA_HASH"
        public: false
        authorization_policy: two_factor
        require_pkce: true
        pkce_challenge_method: S256
        redirect_uris:
          - https://podcast.example.com/auth/oidc/callback
        scopes:
          - openid
          - profile
          - email
          - groups
        response_types:
          - code
        grant_types:
          - authorization_code
        token_endpoint_auth_method: client_secret_basic
```

`authorization_policy` is Authelia's access/MFA policy; it does not assign an OpenPodcast role. The `groups` scope is needed for group-based OpenPodcast access. Do not request `offline_access`; OpenPodcast does not use refresh tokens for this integration.

## 3. Configure OpenPodcast Admin

In Admin, open the sign-in/authentication settings and configure:

| Setting | Example value |
|---|---|
| Login mode | `both` while testing |
| Provider name | `Authelia` |
| Issuer | `https://auth.example.com` |
| Client ID | `openpodcast` |
| Client secret | The original plain secret, not the Authelia hash |
| Redirect URI | `https://podcast.example.com/auth/oidc/callback` |
| Scopes | `openid profile email groups` |
| Groups claim | `groups` |
| Token endpoint auth method | `client_secret_basic` |

Use the Admin **test OIDC** action before saving/enabling OIDC-only sign-in. The issuer must be reachable over trusted HTTPS from both the user's browser and the OpenPodcast server/container.

## 4. Map Authelia groups to OpenPodcast roles

OpenPodcast authorizes OIDC users through its own group mappings. Create an OpenPodcast group with role `admin` and set its OIDC name mapping to the exact group value Authelia sends, for example `openpodcast-admin`. Add the same group to the Authelia user who will administer OpenPodcast. Create a separate `host` mapping if needed.

A successful Authelia login without a matching OpenPodcast group is denied access. Keep local sign-in enabled until the mapped OIDC Admin account has completed a successful login. Only then consider switching to OIDC-only mode or enabling automatic redirect.

## Troubleshooting

- **Redirect URI mismatch:** compare the URI character-for-character in Authelia and OpenPodcast; use the public HTTPS URL, not an internal container URL.
- **Discovery or issuer error:** verify that `https://auth.example.com/.well-known/openid-configuration` is reachable and that its `issuer` exactly matches the value in OpenPodcast.
- **Login succeeds at Authelia but OpenPodcast denies access:** confirm the `groups` scope, `groups` claim and exact OIDC group mapping in OpenPodcast.
- **Client authentication failure:** ensure Authelia has the hash, OpenPodcast has the original secret, and both use `client_secret_basic`.
- **Callback arrives over HTTP:** check HTTPS termination and trusted forwarded headers; see the Traefik note in the README and [Deployment and Operations](https://github.com/floriandvv/Open-Podcast-Studio/wiki/Deployment-and-Operations).

