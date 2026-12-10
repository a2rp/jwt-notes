# 045. Project: Build a Secure Login and Access-Token Flow

## Project goal

Build a small service that authenticates a user, issues a short-lived access token, and protects a profile endpoint. This is a learning blueprint; use your framework's maintained password and JOSE libraries.

## Design first

- Passwords are stored as adaptive password hashes, never plaintext.
- The issuer signs with a configured private key; the API verifies with a trusted public key.
- Use a pinned algorithm such as ES256 or RS256.
- Access tokens have a stable subject, exact issuer, API audience, short expiration, and minimal scopes.
- Login responses and protected endpoints use HTTPS.
- Tokens and passwords never enter logs.

## Issuing a token (pseudocode)

~~~text
function login(email, password):
    user = findUserByNormalizedEmail(email)
    if user is missing or passwordHashDoesNotMatch(user.hash, password):
        return generic 401 response

    now = currentUnixTime()
    claims = {
        iss: configuredIssuer,
        sub: user.opaqueId,
        aud: "https://api.example.test",
        iat: now,
        exp: now + 600,
        jti: randomUniqueId,
        scope: "profile:read"
    }

    token = signWithConfiguredPrivateKey(claims, pinnedAlgorithm)
    return 200 with token and expiration metadata
~~~

Do not reveal whether the email exists. Add rate limits and account-protection controls. The example's 10-minute lifetime is illustrative; choose a lifetime based on risk and architecture.

## Protecting an endpoint

~~~text
function GET /api/profile(request):
    token = parseBearerAuthorizationHeader(request)
    if token is missing:
        return 401

    claims = verifySignatureAndClaims(token, {
        algorithms: ["ES256"],
        issuer: configuredIssuer,
        audience: "https://api.example.test",
        require: ["exp", "sub"]
    })
    if verification fails:
        return generic 401

    if "profile:read" is not in claims.scope:
        return 403

    return profileForSubject(claims.sub)
~~~

The word require is descriptive pseudocode; confirm the exact option in your library. If unsupported, check required claims explicitly after verification. Never use an unverified decoded subject to query private data.

## Exercises

1. Why use a generic login failure?
2. Which claims bind the token to the issuer and API?
3. What must happen before using sub?
4. Should a password or email be placed in the access token?

### Answers

1. To reduce account enumeration and avoid revealing which credential was wrong.
2. iss and aud.
3. Verify the signature and all required claims using trusted configuration.
4. No. Keep tokens minimal and never include passwords; use an opaque subject identifier.

## Challenge

Add a reports endpoint that requires reports:read while keeping the profile route least-privileged.

### Sample answer

Issue only the scopes the user is entitled to. For GET /api/reports, verify the token with the same fixed issuer/audience/algorithm policy, then require reports:read. For GET /api/profile, require profile:read and use the verified subject. Test missing scopes, wrong audience, expired tokens, and forged signatures.

## Key takeaways

- Separate login authentication from API token validation.
- Use a maintained password hasher and JOSE library.
- Verify before reading claims and enforce scope per route.
- Include negative tests and generic external errors.

## Further reading

- [RFC 9068: JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
