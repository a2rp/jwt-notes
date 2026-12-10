# Chapter 009: Registered Claims: iss, sub, aud, and jti

## Goals

Read the most common registered claims and decide which checks an API should apply before trusting them.

## 1. Claims are data with defined names

RFC 7519 registers several standard claim names. The core JWT specification does not require every token to contain every claim. A protocol or application profile can make a claim mandatory. Your verifier should know the expected profile instead of assuming the token is correct because it contains familiar names.

## 2. Issuer: iss

The iss claim identifies the principal that issued the token, commonly as a string such as an identity provider's issuer identifier. A resource server should compare it with the issuer it is configured to trust. It must also ensure that the verification key actually belongs to that issuer.

Example:

~~~json
{"iss":"https://login.example.test/tenant-a"}
~~~

Do not select an arbitrary issuer or key because an untrusted token asks for it. An issuer mismatch means the token is not acceptable for this trust relationship.

## 3. Subject: sub

The sub claim identifies the subject of the token in the issuer's context. It is often an account or service identifier. It need not be a human-readable name. The issuer should make the subject stable enough for its defined purpose, and the consumer should interpret it only in that issuer's namespace.

A subject string alone is not a database lookup authorization. The application may need to resolve it to a local account and check current status or tenant membership.

## 4. Audience: aud

The aud claim identifies the intended recipient or recipients. It may be a single string or an array of strings. A service should require that its own configured audience is present according to its token profile. This prevents a token issued for one API from being accepted by another API just because both trust the same issuer.

Example token for an orders API:

~~~json
{
  "iss":"https://login.example.test",
  "aud":"orders-api"
}
~~~

A reports API should reject this token unless the token profile explicitly includes reports-api as an intended audience.

## 5. Expiration and time claims

The exp, nbf, and iat claims are covered in detail in Chapter 010. Briefly: exp limits acceptance after an expiration time, nbf says the token should not be accepted before a time, and iat records an issuance time. NumericDate values count seconds from the Unix epoch, not milliseconds. A verifier must apply a documented clock-skew policy and avoid accidentally treating a string as a number.

## 6. JWT ID: jti

The jti claim provides an identifier for a particular JWT. An application can use it for correlation, replay prevention in a carefully designed one-time operation, or a revocation list. Merely adding a unique jti does not prevent replay. The server needs state and a rule that checks whether that identifier has already been used or revoked.

Do not use a jti as a password or secret. It is normally visible in the token payload.

## 7. A practical validation profile

A service might require all of these for an access token:

- A signature from a key configured for the expected issuer.
- An exact accepted iss value.
- An aud value containing the service's audience.
- A valid exp, and nbf if the issuer uses it.
- A token type/profile that distinguishes access tokens from other JWTs.
- A valid sub and any application-specific claims required for the route.

The exact profile depends on the protocol. Do not accept a token type just because it has these claim names.

## Practice exercise

A claims set has iss=login-A, sub=person-8, aud=[orders-api, shipping-api], and jti=abc. Mark each purpose.

1. Which claim identifies the issuer?
2. Which identifies the subject?
3. Is a token intended for shipping-api?
4. Does jti by itself stop the token from being reused?

### Answers

1. iss.
2. sub.
3. Yes, if the verifier's expected audience is shipping-api and the configured profile accepts this form.
4. No. The application must record and check use or revocation if it wants one-time or deny-list behavior.

## Coding challenge: reject the wrong audience

An API called billing-api receives a correctly signed token whose aud value is inventory-api. What should happen, and why?

### Challenge answer

The API should reject the token during validation, before the request reaches business logic. The signature only proves integrity under a trusted key; the audience says this token was meant for inventory-api, not billing-api. Accepting it could let a token issued in one context be substituted into another.

## Key takeaways

- iss identifies the issuer, sub the subject, aud the recipient, and jti a particular token identifier.
- Registered claim names are not automatically present or automatically valid.
- Validate the issuer, key ownership, and intended audience explicitly.
- jti does not prevent replay unless application logic checks and records it.

## Further reading

- [RFC 7519, Section 4.1: Registered Claim Names](https://www.rfc-editor.org/rfc/rfc7519#section-4.1)
- [RFC 8725, Section 3.8: Validate Issuer and Subject](https://www.rfc-editor.org/rfc/rfc8725#section-3.8)
- [RFC 8725, Section 3.9: Validate Audience](https://www.rfc-editor.org/rfc/rfc8725#section-3.9)
