# 046. Project: Add Refresh Rotation and Logout

## Project goal

Add a secure way for a client to obtain new short-lived access tokens without asking the user to sign in every few minutes.

## Refresh credentials are different

Access tokens are short-lived credentials presented to APIs. Refresh tokens are presented only to the authorization server and can create new access tokens. Protect refresh tokens more carefully, bind them to a client/session, and never send them to resource APIs.

Refresh tokens may be opaque random values or JWTs. Opaque tokens are often simpler to revoke and rotate because the server stores their state. Use the authorization server's supported protocol rather than inventing a custom refresh format.

## Rotation and reuse detection

On a successful refresh:

1. Validate the refresh credential and client/session status.
2. Atomically mark the presented refresh token as used.
3. Issue a new access token and a new refresh token.
4. Store the new refresh-token relationship.
5. If an already-used refresh token appears again, treat it as possible theft and revoke the associated token family/session according to policy.

The state transition must be atomic to avoid concurrent refresh requests both succeeding. Handle retries carefully: clients may lose a response after the server rotates. Define a short retry/grace policy only if your identity system supports it safely.

## Logout

Logout should invalidate the refresh session at the authorization server. A stateless access JWT may remain valid until expiry unless the API checks a deny list, session version, introspection endpoint, or other revocation mechanism. Tell users what “logout” means in this architecture.

## Exercises

1. Which endpoint should receive a refresh token?
2. What is refresh-token rotation?
3. Why must rotation state be atomic?
4. Does deleting a token from browser storage invalidate a signed access token server-side?

### Answers

1. Only the authorization server's token/refresh endpoint.
2. Each successful use replaces the old refresh token with a new one and records its state.
3. Concurrent requests could otherwise both exchange the same token before either marks it used.
4. No. It removes the local copy but does not invalidate other copies or server acceptance.

## Challenge

Design a refresh-token data model and reuse response.

### Sample answer

Store a cryptographic hash of each opaque refresh token, user/session ID, client ID, issued/expiry time, consumed/revoked status, and family ID. On use, transactionally consume one token and issue its replacement. If a consumed token is reused, revoke that family, require reauthentication, and emit a redacted security event.

## Key takeaways

- Refresh credentials belong at the authorization server.
- Rotation and reuse detection limit stolen refresh-token use.
- Update state atomically.
- Logout semantics depend on server-side revocation strategy.

## Further reading

- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [RFC 6749: OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
