# Chapter 011: Design Minimal, Useful Token Payloads

## Goals

Choose claims that help a receiver, avoid exposing unnecessary data, and reason about token size, freshness, and privacy.

## 1. Put only what the consumer needs

A token may be copied to several systems, stored by a client, included in diagnostics, and retained until expiration. A compact token is still easy to leak. Before adding a claim, ask:

- Which trusted component needs this value?
- Does it need the value on every request?
- Is the value sensitive or personal?
- Can it change during the token lifetime?
- Can the consumer derive or look it up safely instead?

A small access-token claim set might include a subject identifier, issuer, intended audience, expiry, and a narrow scope. The exact required claims depend on the protocol and resource server.

## 2. Signed data is not confidential

A normal signed JWT can be decoded by anyone who gets it. Signing can make changes detectable; it does not conceal the payload. Avoid claims such as:

- Passwords, password hashes, API keys, or recovery codes.
- Full payment details or private health information.
- A large user profile that the API does not need.
- Internal diagnostic data or secrets.

If a system truly needs confidential claims, choose a vetted encryption/profile and recipient model. Encryption adds key distribution, rotation, performance, and operational requirements. It is often safer to keep sensitive information on the server and send only a reference identifier.

## 3. Minimize stale authorization data

Suppose a JWT says a user has the editor role. If the user's role is removed five minutes later, a self-contained token may still carry the old role until its expiry. Whether that is acceptable depends on the risk. Some systems use a short lifetime; others check current permissions in a database or use a revocation/introspection design.

Do not make a token the only source of truth for fast-changing or high-impact permissions unless the revocation model is clear. Claims are snapshots, not live queries.

## 4. Avoid oversized tokens

Every claim adds bytes. Tokens may travel in HTTP headers that pass through browsers, proxies, gateways, and application servers with size limits. Large tokens can cause request failures and increase bandwidth. Do not solve a size problem by moving a bearer token into a URL; URLs are often logged and copied.

Prefer concise identifiers and narrow permissions. Fetch profile data from an API when needed. If a resource server needs a large or frequently changing permission graph, a server-side lookup may be a better design.

## 5. Use explicit types and stable meanings

For a custom claim, document its type and allowed values. A claim named permissions could be an array of strings; the verifier should reject a different type rather than silently coerce it. Include only claims needed by the token's audience. An ID token, access token, and one-time link may need separate profiles and validation rules.

Example of a minimal teaching payload:

~~~json
{
  "iss": "https://login.example.test",
  "sub": "user-482",
  "aud": "playlist-api",
  "exp": 2000000000,
  "scope": "playlist:read"
}
~~~

This is not a signed token. It illustrates a small set of claims and still must be validated by the receiver before use.

## 6. Token design review checklist

Before issuing a token, review:

1. Token purpose and audience.
2. Required claims and exact JSON types.
3. Maximum lifetime and revocation strategy.
4. Sensitive data and privacy impact.
5. Permission freshness and object-level authorization.
6. Maximum encoded size across the request path.
7. Key ownership, algorithm policy, and rotation.
8. Logging and client storage behavior.

## Practice exercise

Choose which values belong in a signed access token for a photo API: subject ID, password, audience, expiry, a narrow photo:read scope, full home address, or a random token ID.

### Answers

Subject ID, audience, expiry, and a narrow scope may be appropriate if required by the profile. A random token ID can be useful for correlation or revocation if the application has a reason to check it. Never include the password. The full home address is unnecessary sensitive data for this API and should be fetched through a separately authorized profile endpoint if the product needs it.

## Coding challenge: reduce a payload

A team proposes a token containing name, email, phone, address, all group memberships, billing history, and an account identifier. The only API operation is to read one user's own playlist. Propose a smaller design and explain how the API should verify ownership.

### Challenge answer

A smaller token could contain the issuer, a stable subject identifier, the playlist API audience, expiry, and a narrow read scope if the API uses scope claims. The API should verify the token and then check that the requested playlist belongs to the validated subject or is shared under current policy. The API can retrieve the display name or other profile fields from a protected profile endpoint instead of embedding them in every request.

## Key takeaways

- Include only claims needed by the intended audience.
- Keep secrets and unnecessary personal data out of readable signed payloads.
- Treat claims as snapshots that can become stale.
- Keep tokens small and avoid moving them into URLs.
- Define exact types, token purpose, lifetime, and revocation behavior.

## Further reading

- [RFC 7519, Section 4: JWT Claims](https://www.rfc-editor.org/rfc/rfc7519#section-4)
- [RFC 8725, Section 2.4: Token Information Disclosure](https://www.rfc-editor.org/rfc/rfc8725#section-2.4)
- [RFC 8725, Section 3: Best Practices](https://www.rfc-editor.org/rfc/rfc8725#section-3)
