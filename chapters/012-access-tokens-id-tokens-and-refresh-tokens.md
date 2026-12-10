# Chapter 012: Access Tokens, ID Tokens, and Refresh Tokens

## Goals

Tell apart three credentials used in common OAuth and OpenID Connect systems, and avoid sending the wrong token to the wrong receiver.

## 1. Access token

An access token is presented to a resource server to request access to protected data or an operation. It represents authorization granted for a client and usually has a scope, audience, or other policy context. An access token may be opaque or self-contained; do not assume it is a JWT unless the issuer's documentation or profile says so.

A resource server validates the access token according to the issuer's rules. If it is a JWT access token, the server may verify a signature and claims locally. If it is opaque, the server may need an introspection endpoint or another agreed mechanism.

## 2. ID token

An OpenID Connect ID token communicates authentication information to the client that requested the sign-in. It identifies the authenticated user in the context of the identity provider and client. Its audience is normally the client application, not every API the client can call.

An API should not accept an ID token as an access token just because both are JWT-shaped. They have different purposes and validation rules. Token substitution can cause serious authorization errors.

## 3. Refresh token

A refresh token is a credential used with the authorization server to obtain new access tokens under the granted authorization. It is generally longer-lived and more powerful than an access token, so it needs especially careful storage, rotation, and theft detection. Refresh tokens are not usually sent to ordinary resource APIs.

The authorization server may use opaque refresh tokens or another format according to its design. The client should follow the provider's official security guidance. Browser-based public clients require particular care; a refresh token should not casually be exposed to page scripts.

## 4. Compare by recipient and job

| Credential | Intended receiver | Main job | Typical checks |
|---|---|---|---|
| Access token | Resource server/API | Access protected resource | Issuer, audience/resource, scope or permissions, expiry, token profile |
| ID token | OpenID Connect client | Communicate sign-in result and identity | Signature, issuer, audience/client ID, nonce when used, time, OIDC rules |
| Refresh token | Authorization server | Obtain replacement access token | Client binding, grant and rotation state, expiry/revocation, provider policy |

This is a conceptual comparison. Exact requirements depend on the protocol profile and provider.

## 5. Example of a safe separation

A web client signs a user in with an OpenID Provider. It validates the ID token as an OIDC client. The client then obtains an access token for orders-api and sends that access token to the API. If the access token expires, the client may use a refresh token only with the authorization server and only according to the configured grant.

The ID token is not copied into every API request. The refresh token is not sent to orders-api. Each credential has a purpose and expected recipient.

## 6. Avoid token substitution

If a resource server accepts any valid JWT from a trusted identity provider, it may accidentally accept an ID token, password reset token, email verification token, or another JWT for the wrong purpose. Define distinct token profiles: expected audience, issuer, required claims, allowed algorithms, token type, and keys where appropriate. RFC 8725 recommends mutually exclusive validation rules for different kinds of JWTs.

## Practice exercise

Pick access token, ID token, or refresh token.

1. Presented to an API to read account data.
2. Used by an OIDC client to learn that a user signed in.
3. Sent to the authorization server to request a new access token.
4. Normally has audience set to the client application.
5. Should be sent to ordinary resource APIs only if they explicitly define that behavior.

### Answers

1. Access token.
2. ID token.
3. Refresh token.
4. ID token.
5. Access token. Do not repurpose another token type without an explicit profile.

## Coding challenge: identify the confused-deputy bug

An API accepts an ID token because its signature is valid and its issuer is trusted. It never checks the audience. Explain the bug and state two fixes.

### Challenge answer

The token may have been issued for a client application rather than this API. A user or client might present it in a context where the API should require an access token, creating token-substitution risk. The API should require the expected API audience and enforce a mutually exclusive access-token profile, including the issuer, allowed algorithms, required claims, and token type as defined by the protocol. It should use the provider's supported access-token validation method.

## Key takeaways

- Access tokens are for resource servers; ID tokens are for OIDC clients; refresh tokens go to the authorization server.
- An access token may be opaque or a JWT.
- JWT shape does not determine token purpose.
- Validate the correct audience and profile to prevent token substitution.
- Refresh tokens deserve strong protection, rotation, and revocation handling.

## Further reading

- [RFC 6749: OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 9068: JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
- [RFC 8725, Section 3.12: Mutually Exclusive Validation Rules](https://www.rfc-editor.org/rfc/rfc8725#section-3.12)
