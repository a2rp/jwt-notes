# Chapter 025: Authentication Middleware and Request Context

## Goals

Place credential validation at a consistent request boundary, create a trusted principal context only after verification, and keep authentication separate from route authorization.

## 1. What middleware does

Middleware runs around request handling. Authentication middleware extracts the credential, validates it, and makes a small trusted identity context available to later code. It should not make every business decision or pass unverified claim objects deeper into the application.

A useful flow is:

~~~text
HTTP request
  -> parse one Authorization: Bearer credential
  -> verify signature and required claims
  -> create trusted request identity
  -> route checks permission and resource policy
  -> response
~~~

If authentication fails, the request should stop before protected business logic runs.

## 2. Example using jose with a Node-style request

This example shows the security boundary, not a complete server framework. The request header accessor is represented as a function argument so the same logic can be adapted to an HTTP framework.

~~~js
import { jwtVerify } from 'jose';

const ISSUER = 'https://login.example.test';
const AUDIENCE = 'playlist-api';
const ALLOWED_ALGORITHMS = ['ES256'];

export async function authenticateBearer(authorization, publicKey) {
  if (typeof authorization !== 'string') {
    throw new Error('unauthenticated');
  }

  const match = /^Bearer ([^\\s,]+)$/i.exec(authorization);
  if (!match) {
    throw new Error('unauthenticated');
  }

  const token = match[1];
  const { payload, protectedHeader } = await jwtVerify(token, publicKey, {
    algorithms: ALLOWED_ALGORITHMS,
    issuer: ISSUER,
    audience: AUDIENCE,
  });

  if (protectedHeader.typ !== 'JWT') {
    throw new Error('unauthenticated');
  }
  if (typeof payload.sub !== 'string' || payload.sub.length === 0) {
    throw new Error('unauthenticated');
  }
  if (typeof payload.exp !== 'number') {
    throw new Error('unauthenticated');
  }

  // Return only the validated fields the application needs.
  return Object.freeze({
    subject: payload.sub,
    scope: typeof payload.scope === 'string' ? payload.scope : '',
  });
}
~~~

The sample deliberately maps the library error to a generic unauthenticated result. In production, use a typed error or result object rather than using the same generic Error for every internal condition. Return a generic 401 to clients, while keeping careful, redacted diagnostics for operators. Do not include the token in error messages.

## 3. Authentication is not route authorization

A route should check the validated identity and its own policy. For example, the playlist route might require playlist:read and still verify ownership of the requested playlist. A subject ID alone does not prove the user owns every playlist.

Avoid a global middleware that grants access solely because a token passed signature validation. Protected routes should declare the required permission and perform object-level checks.

## 4. Middleware failure behavior

- Missing or malformed Bearer credentials: reject as unauthenticated.
- Signature, issuer, audience, time, type, or required-claim validation failure: reject; do not continue.
- Valid identity but insufficient permission: let the authorization layer return a forbidden result.
- Verification service unavailable: follow a deliberate availability policy; do not silently accept an unverified token.

If requests may carry multiple Authorization values, define and enforce a strict rule. Avoid ambiguous parsing and do not search alternate query or cookie locations unless the application profile explicitly uses them.

## Practice exercise

1. Should the middleware attach payload claims to the request before verifying the signature?
2. What should a route check after authentication middleware succeeds?
3. Should client error responses include the detailed JOSE exception and the raw token?
4. If the JWT is valid but lacks the required permission, is that an authentication or authorization failure?

### Answers

1. No. Unverified claims remain attacker-controlled data.
2. The required permission and current resource-level policy for the requested action.
3. No. Return a generic response and ensure logs do not contain bearer credentials.
4. Authorization failure.

## Coding challenge: complete the route boundary

A handler receives req.auth.subject from middleware and returns a playlist by ID. Write three checks the handler or service should perform before returning the playlist.

### Challenge answer

It should verify that the playlist exists, that the subject is allowed to read that playlist under ownership/sharing/tenant policy, and that the validated permissions include the required read action. It should also handle disabled or deleted accounts if the product requires a current status lookup. Authentication success alone is not enough.

## Key takeaways

- Centralize token parsing and verification at a well-defined request boundary.
- Only create trusted request identity after all required checks succeed.
- Pass minimal validated identity data, not raw unverified claims.
- Keep route authorization and resource ownership checks separate.
- Fail closed and never leak tokens in logs or error responses.

## Further reading

- [jose: jwtVerify documentation](https://github.com/panva/jose/blob/main/docs/jwt/verify/functions/jwtVerify.md)
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
