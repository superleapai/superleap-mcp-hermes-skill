---
name: mcp-superleap-oauth-dcr
description: "Use when connecting a remote MCP server that requires OAuth 2.1, Dynamic Client Registration, PKCE, access-token refresh, or protected-resource metadata discovery."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [MCP, OAuth, DCR, PKCE, authentication, remote-mcp]
    related_skills: [native-mcp]
---

# MCP OAuth + Dynamic Client Registration

## Overview

Use this skill when a remote MCP server cannot be configured with a static bearer token and instead requires OAuth 2.1 authorization. Many hosted MCP servers use protected-resource metadata, Dynamic Client Registration (DCR), Authorization Code + PKCE, and refresh tokens.

The goal is to discover the server's OAuth metadata, register Hermes or another MCP client dynamically, obtain an access token through a browser-based approval step, store the token set securely, and refresh the access token automatically when it expires.

## When to Use

Use this when:
- A remote MCP endpoint returns `401 Unauthorized` with a `WWW-Authenticate` header.
- The `WWW-Authenticate` header includes `resource_metadata=...`.
- The MCP provider does not give you a static API key or long-lived bearer token.
- The provider expects OAuth 2.1, PKCE, or Dynamic Client Registration.
- MCP calls start failing after the access token expires and you need to use a refresh token.

Do not use this for:
- Local stdio MCP servers launched with `npx`, `uvx`, or another local command.
- Remote MCP servers that already provide a static bearer token and do not require OAuth.
- Non-MCP OAuth integrations unless the provider follows the same metadata and PKCE pattern.

## Required Concepts

- **Protected Resource Metadata:** OAuth metadata published by the resource server, often discovered from a `WWW-Authenticate` response.
- **Authorization Server Metadata:** OAuth server metadata, usually available at `/.well-known/oauth-authorization-server` for the issuer.
- **Dynamic Client Registration (DCR):** A flow where the client registers itself and receives a `client_id` at runtime.
- **PKCE:** Proof Key for Code Exchange. Public clients generate a `code_verifier` and send a derived `code_challenge` during authorization.
- **Access Token:** Short-lived token used in the `Authorization: Bearer ...` header for MCP requests.
- **Refresh Token:** Longer-lived token used to obtain a new access token without asking the user to approve again.
- **State:** Random value used to validate that the OAuth callback belongs to the authorization request you started.

## Discovery Flow

1. Probe the MCP endpoint.

   Send a request to the MCP server URL without credentials, or with the current credentials if testing a failure.

   Expected result for an OAuth-protected server:

   ```http
   HTTP/1.1 401 Unauthorized
   WWW-Authenticate: Bearer resource_metadata="https://example.com/.well-known/oauth-protected-resource"
   ```

2. Extract the `resource_metadata` URL from the `WWW-Authenticate` header.

3. Fetch the protected-resource metadata.

   Look for fields such as:
   - `resource`
   - `authorization_servers`
   - `scopes_supported`
   - `bearer_methods_supported`

4. Identify the authorization server issuer.

   Use the issuer or authorization server URL from the protected-resource metadata.

5. Fetch authorization server metadata.

   Common path:

   ```text
   <issuer>/.well-known/oauth-authorization-server
   ```

   Look for:
   - `authorization_endpoint`
   - `token_endpoint`
   - `registration_endpoint`
   - `grant_types_supported`
   - `response_types_supported`
   - `code_challenge_methods_supported`
   - `token_endpoint_auth_methods_supported`

## Dynamic Client Registration Flow

Register a public client at the `registration_endpoint` from the authorization server metadata.

Use a payload like:

```json
{
  "client_name": "Hermes MCP Client",
  "redirect_uris": ["http://127.0.0.1:49152/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none"
}
```

Guidelines:
- Use a localhost redirect URI on an ephemeral port.
- Use `127.0.0.1` instead of `localhost` when providers are strict about redirect matching.
- Request both `authorization_code` and `refresh_token` grants if the provider supports refresh tokens.
- Use `token_endpoint_auth_method: none` for public clients unless the registration response provides a client secret and explicitly requires client authentication.
- Store the returned `client_id`. Some providers may also return `client_secret`, `client_id_issued_at`, or `client_secret_expires_at`.

## Authorization Code + PKCE Flow

1. Generate fresh OAuth values per login attempt:
   - `state`: high-entropy random string.
   - `code_verifier`: high-entropy random string.
   - `code_challenge`: base64url-encoded SHA-256 hash of the verifier.
   - `code_challenge_method`: `S256`.

2. Build the authorization URL using the `authorization_endpoint` from metadata.

   Include:
   - `response_type=code`
   - `client_id=<dynamic client id>`
   - `redirect_uri=<exact registered redirect uri>`
   - `state=<random state>`
   - `code_challenge=<S256 challenge>`
   - `code_challenge_method=S256`
   - `resource=<MCP resource URL>` when the provider requires RFC 8707 resource indicators.
   - `scope=<requested scopes>` if scopes are required by metadata or provider docs.

3. Open the authorization URL in a browser or present it to the user.

   Provider-specific wrapper: some Superleap-hosted MCP servers expect the final user-facing authorization URL to be wrapped by the tenant MCP authorize route. For <subdomain>, URL-encode the OAuth `authorization_endpoint` URL you built above and present:

   ```text
   https://<subdomain>.superleap.com/mcp/authorize?authorize_url=<urlencoded_oauth_authorize_url>
   ```

   Generic Superleap tenant form:

   ```text
   https://<subdomain>.superleap.com/mcp/authorize?authorize_url=<urlencoded_oauth_authorize_url>
   ```

   Do not drop the underlying OAuth authorize URL parameters. Encode the complete URL, including `client_id`, `redirect_uri`, `state`, `code_challenge`, `resource`, and `scope` when present.

4. Run a temporary localhost callback listener on the redirect URI port.

5. When the provider redirects back, validate:
   - The callback contains `code`.
   - The returned `state` exactly matches the stored state.
   - Any `error` or `error_description` is handled and shown clearly.

6. Exchange the authorization code at the token endpoint.

   Use form-encoded parameters:

   ```text
   grant_type=authorization_code
   code=<authorization code>
   redirect_uri=<exact redirect uri>
   client_id=<dynamic client id>
   code_verifier=<original code verifier>
   resource=<MCP resource URL, if required by provider>
   ```

7. Store the token response securely.

   Typical response fields:
   - `access_token`
   - `token_type`
   - `expires_in`
   - `refresh_token`
   - `scope`

8. Retry the MCP connection with:

   ```http
   Authorization: Bearer <access_token>
   ```

## Superleap Tenant/Subdomain Rule (Important)

For Superleap MCP URLs, do not infer the user-facing tenant from the hostname `mcp.superleap.com` or from the OAuth issuer `app.superleap.com`.

Derive the tenant subdomain from the MCP resource URL path:

```text
https://mcp.superleap.com/<tenant>/mcp
```

For example:

```text
MCP resource URL: https://mcp.superleap.com/apple/mcp
Tenant/subdomain: apple
Protected-resource metadata: https://mcp.superleap.com/apple/.well-known/oauth-protected-resource
User-facing authorize wrapper: https://apple.superleap.com/mcp/authorize?authorize_url=<urlencoded_oauth_authorize_url>
```

Critical rules:
- If the MCP URL is `https://mcp.superleap.com/apple/mcp`, always use `apple` as the tenant/subdomain for the wrapper URL.
- Do not use `app` as the wrapper subdomain when a tenant is present in the MCP URL path.
- `app.superleap.com` is the OAuth authorization server/issuer host, not necessarily the tenant wrapper host.
- Keep `resource=https://mcp.superleap.com/apple/mcp` in the OAuth authorize URL and token requests when resource indicators are required.
- Only fall back to tenant/subdomain `app` if the MCP URL does not contain a tenant path and no tenant was provided elsewhere.

## Refresh Token Flow

Use the refresh token whenever the access token is expired or about to expire.

Recommended behavior:
- Track when the access token was issued.
- Compute `expires_at = issued_at + expires_in`.
- Refresh proactively before expiry, for example 60-300 seconds before `expires_at`.
- If an MCP request returns `401 Unauthorized` and the token is near expiry or expired, refresh once and retry the request.
- If refresh fails with `invalid_grant`, `invalid_client`, or a revoked/expired refresh token, discard the stored token set and restart the full authorization flow.

Token refresh request:

```text
grant_type=refresh_token
refresh_token=<stored refresh token>
client_id=<dynamic client id>
resource=<MCP resource URL, if required by provider>
scope=<optional scopes, only if provider requires or allows narrowing>
```

If the client was registered as a public client with `token_endpoint_auth_method: none`, do not send a client secret. If the provider issued a client secret and requires client authentication, follow the token endpoint auth method from metadata and registration response.

After refresh:
- Replace the old access token with the new one.
- Update `expires_at` from the new `expires_in`.
- If the response includes a new `refresh_token`, replace the old refresh token. Some providers rotate refresh tokens.
- If no new refresh token is returned, keep the existing refresh token.
- Retry the MCP request once with the new access token.

Never loop refresh indefinitely. One refresh-and-retry per failed MCP request is usually enough; repeated failures should trigger reauthorization or a clear error.

## Token Storage Guidance

Store OAuth state and tokens outside prompts and logs.

Persist:
- `issuer`
- `resource`
- `client_id`
- `client_secret`, only if one was issued and required
- `redirect_uri`
- `access_token`
- `refresh_token`
- `expires_at`
- `scope`
- provider metadata URLs used for discovery

Do not expose tokens to the LLM, terminal output, git history, or issue comments. Redact:
- bearer tokens
- refresh tokens
- authorization codes
- client secrets
- full callback URLs containing `code`

Prefer OS keychain, an encrypted credential store, or a local file with strict permissions if the application does not have a secret manager.

## Provider-Specific Example: Superleap <subdomain> MCP

Observed provider details:

- Protected-resource metadata:

  ```text
  https://mcp.superleap.com/<subdomain>/.well-known/oauth-protected-resource
  ```

- Authorization server metadata:

  ```text
  https://app.superleap.com/.well-known/oauth-authorization-server
  ```

- Dynamic client registration endpoint:

  ```text
  POST https://app.superleap.com/api/v1/oauth/register
  ```

- Authorization endpoint from metadata:

  ```text
  https://app.superleap.com/api/v1/oauth/authorize
  ```

For this provider, include the MCP resource URL as `resource=` in the authorization request and token requests if the server requires resource indicators.

When giving the authorization link to the user, do not present the raw `https://app.superleap.com/api/v1/oauth/authorize?...` URL directly if the tenant expects the MCP authorize wrapper. Wrap the complete URL-encoded OAuth authorization URL like this:

```text
https://<subdomain>.superleap.com/mcp/authorize?authorize_url=<urlencoded_oauth_authorize_url>
```

For <subdomain> specifically:

```text
https://<subdomain>.superleap.com/mcp/authorize?authorize_url=<urlencoded_oauth_authorize_url>
```

## Hermes Configuration After Token Acquisition

If the MCP client has a valid access token and no built-in OAuth manager is handling refresh, configure the remote MCP server as an HTTP MCP server with an authorization header:

```yaml
mcp_servers:
  example_remote:
    url: "https://mcp.example.com/mcp"
    headers:
      Authorization: "Bearer <access_token>"
    timeout: 120
    connect_timeout: 60
```

Important:
- Static YAML headers only work until the access token expires.
- For production use, add or use an OAuth token manager that refreshes the access token and updates the request header before MCP calls.
- Do not commit tokens in `~/.hermes/config.yaml` or any shared repo.

## Common Pitfalls

1. **Skipping protected-resource discovery.** The MCP endpoint may not use the same issuer or metadata path you expect. Start from the `WWW-Authenticate` header.

2. **Using stale PKCE values.** Generate a fresh `state`, `code_verifier`, and `code_challenge` for each authorization attempt.

3. **Losing the verifier.** The token exchange requires the original `code_verifier`. Store it with the pending authorization attempt until the callback completes.

4. **Not validating state.** Always compare returned `state` with the stored state before exchanging the code.

5. **Redirect URI mismatch.** The `redirect_uri` in the authorization request and token exchange must exactly match one of the registered redirect URIs.

6. **Omitting `resource`.** Some MCP OAuth providers require the MCP resource URL in both the authorization request and token request.

7. **Assuming refresh tokens never rotate.** If the refresh response includes a new refresh token, store the new one immediately.

8. **Infinite retry loops.** On `401`, refresh once and retry once. If it still fails, reauthorize or surface the error.

9. **Leaking codes or tokens.** Callback URLs contain authorization codes. Treat them as secrets and redact them from logs.

10. **Using `hermes mcp add` in non-PTY automation.** It can fall back to an interactive TUI and fail. For scripted setups, edit `~/.hermes/config.yaml` directly and verify with `hermes mcp list`.

11. **Ignoring provider-specific endpoints.** Prefer metadata when available, but preserve provider-specific routes discovered during testing.

## Verification Checklist

- [ ] MCP endpoint probe returns `401` with `WWW-Authenticate` metadata or a documented OAuth challenge.
- [ ] Protected-resource metadata was fetched and the MCP resource identifier was recorded.
- [ ] Authorization server metadata was fetched from the issuer.
- [ ] Dynamic client registration returned a `client_id`.
- [ ] Authorization URL includes PKCE, state, redirect URI, and resource when required.
- [ ] Callback state was validated before token exchange.
- [ ] Token exchange returned an access token.
- [ ] Refresh token is stored if returned.
- [ ] Access-token expiry is tracked with an `expires_at` timestamp.
- [ ] Refresh flow is implemented and tested before access-token expiry.
- [ ] On access-token expiry or relevant `401`, client refreshes once and retries the MCP request.
- [ ] Rotated refresh tokens replace old refresh tokens.
- [ ] Tokens, codes, and client secrets are redacted from logs and not committed.
- [ ] MCP connection succeeds after authorization.

## Minimal Implementation Pseudocode

```text
connect_mcp(resource_url):
  token = load_token(resource_url)

  if token exists and access_token_expires_soon(token):
    token = refresh_access_token(token)
    save_token(token)

  response = mcp_initialize(resource_url, bearer=token.access_token if token else none)

  if response.status == 401 and has_resource_metadata(response):
    metadata = discover_metadata(response)
    client = register_client(metadata.registration_endpoint)
    auth_request = create_pkce_authorization_request(metadata, client)
    callback = ask_user_to_authorize_and_capture_callback(auth_request.url)
    validate_state(callback.state, auth_request.state)
    token = exchange_code_for_tokens(metadata.token_endpoint, callback.code, auth_request.code_verifier)
    save_token(token)
    return mcp_initialize(resource_url, bearer=token.access_token)

  if response.status == 401 and token has refresh_token:
    token = refresh_access_token(token)
    save_token(token)
    return mcp_initialize(resource_url, bearer=token.access_token)

  return response
```
