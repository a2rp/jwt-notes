# 048. Capstone: Design, Threat-Model, Test, and Document JWT Authentication

## Capstone brief

Design authentication for a web app with a browser client, an identity provider, and an orders API. The API must support short sessions, key rotation, logout, and least-privileged routes.

Your submission is a design document, not production code. State assumptions clearly.

## Step 1: Draw the trust boundaries

List the browser, identity provider, API gateway (if any), orders service, key store/JWKS, and logging system. For every arrow, record which credential is sent, over which protected channel, and which component verifies it.

## Step 2: Choose token purpose and claims

Specify whether the API receives an OAuth access token. Define the trusted issuer, exact audience, pinned algorithm, required time claims, subject format, minimal scopes, and token lifetime. Explain which claims are deliberately omitted and why.

## Step 3: Threat-model

Consider at least these threats:

- forged or altered signature
- wrong issuer or audience
- algorithm confusion or unsecured token
- stolen/replayed bearer token
- XSS, CSRF, and unsafe browser storage
- weak or exposed signing key
- attacker-controlled kid or JWKS URL
- refresh-token theft and reuse
- stale key cache and rotation outage
- excessive claims or token leakage in logs

For each threat, list prevention, detection, and response.

## Step 4: Define policy and lifecycle

Document login, access-token validation, route authorization, refresh rotation, logout, key rotation, and compromised-key response. Specify 401 versus 403 behavior and how failures are monitored.

## Step 5: Build a test matrix

Include valid, expired, malformed, altered, wrong-issuer, wrong-audience, wrong-algorithm, missing-required-claim, missing-scope, unknown-kid, old/new rotation-key, and key-service-outage cases. Assert that tokens never appear in logs.

## Exercises

1. Which component should define trusted issuer and audience?
2. Why are access tokens audience-specific?
3. What is your revocation plan for already-issued access tokens?
4. Which tests demonstrate that authorization is separate from authentication?

### Answers

1. The resource server's trusted application configuration, ideally aligned with the issuer's metadata; never the untrusted token itself.
2. So a token issued for one recipient cannot be casually substituted at a different API.
3. Possible policies include short access-token lifetime, deny list, session version, introspection, or sender-constrained credentials, with trade-offs documented.
4. A valid token without a required scope should authenticate but fail route authorization, typically with 403.

## Challenge

Write a one-page security review for the capstone. Include assumptions, trust boundaries, algorithm/key choice, claim policy, browser strategy, rotation, revocation, and five negative tests.

### Sample answer outline

- Assumptions: HTTPS, trusted OIDC provider, browser app, separate orders API.
- API accepts only the provider's configured access-token type, pinned RS256/ES256, exact issuer and orders audience, exp and sub required.
- Browser uses a BFF or short-lived in-memory access token; refresh credentials are HttpOnly/Secure cookies with CSRF defenses.
- API uses cached trusted JWKS with bounded refresh; rotation overlap is tested; compromised keys are rejected and sessions invalidated.
- Routes require explicit scopes plus order ownership checks.
- Tests cover altered signature, wrong audience, expiry, unsupported alg, and valid token missing scope.
- Logs store request IDs and failure categories, never tokens.

## Review rubric

A strong design:
- separates authentication from authorization;
- identifies the exact trusted issuer, recipient, and algorithms;
- addresses browser storage and CSRF/XSS;
- minimizes claims and exposure;
- defines key rotation, refresh reuse, and logout semantics;
- includes useful negative tests and safe diagnostics.

## Further reading

- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
