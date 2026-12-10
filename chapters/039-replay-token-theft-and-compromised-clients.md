# 039. Replay, Token Theft, and Compromised Clients

## Learning goals

Explain replay attacks, identify how bearer tokens are stolen, and choose defenses that reduce impact.

## Bearer tokens can be replayed

A bearer token is usable by whoever possesses it. If an attacker copies a still-valid token, they may replay it until it expires or the server otherwise rejects it. Signing prevents undetected modification; it does not prevent copying or replay.

Common exposure paths include browser XSS, device malware, debug logs, crash reports, URL query strings, public repositories, insecure transport, and over-broad observability systems.

## Reduce risk

- Use HTTPS everywhere and never place tokens in URLs.
- Keep token lifetimes short and permissions narrow.
- Store tokens carefully and avoid logging their values.
- Use refresh-token rotation and detect reuse where supported.
- Revoke sessions or maintain a server-side denial mechanism when immediate invalidation is needed.
- For high-risk APIs, consider sender-constrained tokens such as mutual-TLS-bound or DPoP-bound access tokens, where supported.
- Rate-limit sensitive endpoints and monitor unusual usage.

Sender constraint can reduce the usefulness of a stolen token, but it adds protocol and key-management complexity. A compromised client may still misuse a token while it is active.

## Exercises

1. Does a JWT signature prevent replay?
2. What is a bearer token?
3. Name three common token exposure paths.
4. What does refresh-token rotation add?

### Answers

1. No. A signature detects modification; a copied token can still be replayed until rejected or expired.
2. A credential usable by the party that bears or possesses it.
3. Examples include XSS, logs, URLs, insecure transport, malware, or public source control.
4. It replaces the refresh token on use and can reveal suspicious reuse of an old token.

## Challenge

A valid access token appears in application logs. What immediate and follow-up actions should the team consider?

### Sample answer

Restrict log access, stop further logging, assess exposure and token privileges/lifetime, revoke or invalidate the affected session where feasible, and investigate access to the logs. Remove the token from retained logs according to incident policy, rotate impacted credentials if needed, and add redaction tests.

## Key takeaways

- Signatures do not provide confidentiality or replay prevention.
- Treat access tokens as credentials.
- Minimize lifetime, authority, and exposure.
- Plan for revocation and incident response.

## Further reading

- [RFC 6750: OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication](https://www.rfc-editor.org/rfc/rfc8705)
