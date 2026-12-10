# 033. Build a Resource Server and Protect API Routes

## Learning goals

A resource server hosts protected data or operations. This chapter turns token validation into a route-protection checklist.

## Authentication happens before authorization

For each request, a resource server should:

1. Require the expected credential location, usually Authorization: Bearer.
2. Parse the compact token safely and reject malformed input.
3. Select a verification key only from a configured trusted issuer/key set.
4. Pin accepted algorithms and verify the signature.
5. Check issuer, this API's audience, expiration, and any required claims.
6. Map a stable subject and scopes/roles to an authorization decision.
7. Attach a small trusted principal to request context.
8. Reject unauthorized access and avoid logging token contents.

Do not authorize using claims from an unverified decode. Do not let the client select arbitrary keys or algorithms.

## Route policy example

Imagine these API routes:

- GET /api/profile: authenticated subject may read their own profile.
- GET /api/reports: requires reports:read.
- POST /api/reports: requires reports:write and an additional business permission.

A valid token only proves a configured issuer signed a token with expected claims. The route still checks whether that principal may perform the operation.

## Pseudocode

~~~text
principal = verifyAccessToken(bearerToken, {
  issuer: configuredIssuer,
  audience: "https://api.example.test",
  algorithms: ["RS256"],
  requireExpiration: true
})

if principal is invalid:
    return 401

if not policy.allows(principal, request.route, request.method):
    return 403

handleRequest(principal)
~~~

A 401 generally means authentication is missing or invalid. A 403 generally means the identity is authenticated but lacks permission. APIs should use status codes consistently without revealing sensitive validation detail.

## Exercises

1. What must happen before reading role claims?
2. What is the difference between 401 and 403?
3. Why does a valid signature not automatically authorize a route?
4. Why should the API use a configured issuer key set?

### Answers

1. Verify the signature and validate required claims, including issuer and audience.
2. 401 indicates missing/invalid authentication; 403 indicates insufficient authorization for an authenticated caller.
3. Authentication establishes a trusted identity/token; authorization checks policy for the requested action.
4. It constrains trust to known issuers and keys rather than attacker-controlled input.

## Challenge

Write a policy for GET /invoices/{id}. The user may read invoices they own; finance admins may read any invoice.

### Sample answer

Verify the access token first. Load the invoice using the route ID. Allow if the verified subject owns it, or if a verified finance-admin permission is present. Otherwise return 403. Never trust an owner ID supplied in the request body as proof.

## Key takeaways

- Verify first, authorize second.
- Match the audience to this API.
- Make route permissions explicit and least-privileged.
- Keep failures generic to callers and detailed only in protected diagnostics.

## Further reading

- [RFC 9068: JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
