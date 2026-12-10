# 047. Project: Protect an API Resource Server

## Project goal

Protect a small API with JWT verification, route-level authorization, and tests. The API does not issue tokens; it trusts a configured identity provider.

## Configuration

For this project, define these values outside code:

- trusted issuer URL
- this API's audience
- allowed signing algorithm
- trusted JWKS endpoint associated with the issuer
- required claims and clock-skew policy

Use the identity provider's official metadata and maintained JOSE library. Do not follow a JWKS URL from an arbitrary token header.

## Request pipeline

~~~text
request
  -> parse one Bearer credential from Authorization
  -> reject missing/malformed/oversized credential
  -> get compatible key from trusted JWKS cache
  -> verify signature with pinned algorithm
  -> validate issuer, audience, exp, nbf, and required subject
  -> create trusted principal in request context
  -> authorize route policy
  -> execute handler
~~~

Authentication middleware should not silently accept a token if the key service is unavailable. Define whether the API fails closed; for protected routes, it normally must.

## Example policies

- GET /health: public, returns no sensitive data.
- GET /api/me: any authenticated principal.
- GET /api/orders: requires orders:read.
- POST /api/orders: requires orders:write and application-level checks.

A scope does not replace ownership checks. For example, orders:read may permit reading orders generally, but each request may still need to confirm the order belongs to the caller's tenant.

## Exercises

1. Why should the resource server get JWKS configuration from trusted metadata/configuration?
2. What should happen when verification key retrieval fails?
3. Why do scopes not replace object-level authorization?
4. Which identity value belongs in request context?

### Answers

1. To prevent attacker-controlled headers from selecting arbitrary keys or network locations.
2. Protected requests should fail closed according to a documented availability policy.
3. A caller may have a broad permission but still not own a specific resource or tenant.
4. A stable subject from a successfully verified token, along with minimal trusted claims needed by policy.

## Challenge

Protect GET /tenants/{tenantId}/invoices/{invoiceId} for a user who can read only their own tenant.

### Sample answer

Validate the token and require invoice:read. Compare the route tenantId to the tenant identifiers in the verified principal or load the invoice and check ownership in the database. Return 403 (or a privacy-preserving 404 policy) when access is not allowed. Never trust tenantId from an unverified token or request body.

## Key takeaways

- Configure trust out of band and fail closed on protected routes.
- Separate middleware validation from route authorization.
- Apply object and tenant ownership rules.
- Test key rotation, outages, and negative token cases.

## Further reading

- [RFC 9068: JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
