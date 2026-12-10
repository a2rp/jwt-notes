# 032. JWT in OAuth 2.0 and OpenID Connect

## Learning goals

Distinguish OAuth access tokens from OpenID Connect ID tokens, understand JWT as one possible token format, and identify the audience for each token.

## OAuth and OpenID Connect solve different problems

OAuth 2.0 is an authorization framework: a client obtains delegated access to a resource. OpenID Connect (OIDC) adds an identity layer on top of OAuth 2.0 so a client can authenticate an end user.

A JWT is a format, not a protocol and not a promise that a token is an access token. OAuth access tokens can be JWTs or opaque strings. OIDC ID tokens are JWTs with a defined purpose and claims.

## Access token versus ID token

- **Access token:** presented to a resource server/API. Its audience is the API. The API checks its signature or introspects it, then enforces scopes/permissions.
- **ID token:** returned to an OIDC client to communicate authentication facts. Its audience is the client application. The client validates it according to OIDC.

Do not send an ID token to an API as if it were an access token. Do not accept an access token as proof of a browser login unless the protocol explicitly defines that usage.

## Simplified flow

1. User agent is redirected to the identity provider.
2. Client uses Authorization Code flow, normally with PKCE for public clients.
3. Client checks the OIDC response state and nonce as applicable.
4. Client exchanges the authorization code.
5. Client validates the ID token for its own audience and issuer.
6. Client calls an API with an access token intended for that API.

JWT parsing alone is not token validation. Follow the protocol's complete validation rules and use maintained libraries.

## Exercises

1. Is OAuth a JWT format?
2. Who is the audience of an API access token?
3. Who is the audience of an OIDC ID token?
4. Why should an API reject an ID token intended for a frontend client?

### Answers

1. No. OAuth is an authorization framework; JWT is a token representation format.
2. The resource server/API receiving it.
3. The OIDC client application.
4. The token has a different purpose and audience; accepting it confuses trust boundaries and can enable token substitution.

## Challenge

Your React app receives an ID token and access token. Which one should it send to the orders API, and what must the API check?

### Sample answer

Send only the access token whose audience is the orders API. The API validates its signature using the trusted issuer's configured keys, pins accepted algorithms, checks issuer/audience/time, and enforces the granted scopes or permissions. The frontend validates its ID token according to OIDC for its own sign-in flow.

## Key takeaways

- OAuth authorization, OIDC authentication, and JWT formatting are related but distinct.
- Access tokens and ID tokens have different consumers and audiences.
- Never infer purpose from the fact that a token is a JWT.
- Use protocol-aware libraries and validation rules.

## Further reading

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 6749: OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749)
- [RFC 9068: JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
