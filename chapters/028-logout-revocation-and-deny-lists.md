# Chapter 028: Logout, Revocation, and Deny Lists

## Goals

Understand why deleting a token from the client does not revoke a copied token and compare practical revocation strategies.

## 1. Client logout and server revocation differ

A client can delete its local access and refresh tokens when a user logs out. That prevents the normal client from sending them again, but it does not make a copied, still-valid bearer token disappear. A self-contained signed JWT can remain cryptographically valid until expiry unless the resource server checks additional state or rejects its signing key.

Write logout behavior as a product and security requirement: does it mean “clear this device,” “end the refresh session,” “revoke every session,” or “make all access tokens unusable immediately”? Those are different guarantees.

## 2. Common strategies

- **Short access-token lifetime:** limits how long a copied token works, but is not immediate revocation.
- **Refresh-token revocation:** stops future access-token renewal, but existing access tokens may continue until expiry.
- **Deny list:** record a token identifier or digest and reject it until its expiry; this adds a lookup on requests.
- **Introspection or session lookup:** ask a trusted server whether the token/session remains active; this adds dependency and latency, often with caching trade-offs.
- **Signing-key removal:** can invalidate many tokens at once, but is broad and may cause an outage or require all services to refresh keys.
- **Server-side sessions:** provide centralized revocation with session state, if that architecture fits.

Choose a strategy that meets the required revocation speed and operational constraints.

## 3. Deny-list design

If using jti, the server should ensure it is present, unique enough for the application, and validated as part of the expected token profile. A deny list can store the token ID or a cryptographic digest rather than the raw bearer token. Keep entries only as long as relevant—usually until the token could no longer be accepted, accounting for configured clock tolerance. Protect and monitor the store.

Every lookup introduces availability and consistency questions. If the deny-list store is unavailable, define whether sensitive operations fail closed. Never silently accept a token because revocation state could not be checked when immediate revocation is a requirement.

## 4. Logout flow example

A web app receives a logout request. It can clear its local/session cookie, revoke the refresh grant at the authorization server if supported, and optionally add active access-token identifiers to a resource-server deny list. The response should make clear which devices or grants were ended. If the app cannot immediately revoke already-issued access tokens, it should not claim that every copied token has become unusable instantly.

## Practice exercise

1. Does removing a JWT from localStorage invalidate an attacker's copy?
2. Does revoking a refresh token necessarily invalidate an existing access token immediately?
3. What does a deny list add to an otherwise stateless JWT API?
4. What can happen if a signing key is removed during an emergency?

### Answers

1. No. It only removes the normal client's copy.
2. Not necessarily. The access token may remain accepted until expiry unless another revocation check exists.
3. Server-side state and a per-request lookup (or a safe cache) that can reject selected tokens.
4. Tokens signed by that key may fail verification, which can contain compromise but may also disrupt many legitimate clients.

## Coding challenge: write an honest logout promise

Your application revokes refresh tokens but accepts issued access JWTs until their 10-minute expiry. Write a truthful sentence for the logout behavior.

### Challenge answer

“Logging out clears this device and revokes its ability to obtain new access tokens. Access tokens already issued may remain usable for up to their remaining lifetime, subject to the API's validation policy.” If the product requires immediate invalidation, add and test a revocation mechanism before making that stronger promise.

## Key takeaways

- Client deletion is not the same as server-side revocation.
- Refresh-token revocation may stop renewal while existing access tokens remain valid.
- Deny lists and introspection add state and operational dependencies.
- Align logout promises with the actual revocation guarantee and test outages.

## Further reading

- [RFC 7519, Section 4.1.7: jti](https://www.rfc-editor.org/rfc/rfc7519#section-4.1.7)
- [RFC 7009: OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
- [RFC 7662: OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
