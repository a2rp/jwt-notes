# 049. JWT Glossary and Final Review Checklist

## Glossary

- **Access token:** credential presented to a resource server to request access.
- **Audience (aud):** intended recipient or recipients of a token.
- **Bearer token:** credential usable by whoever possesses it.
- **Claim:** a named value in a JWT payload.
- **Compact serialization:** period-separated Base64URL segments used by compact JWS/JWE.
- **CSRF:** attack that tricks a browser into sending an authenticated request.
- **JWA:** JSON Web Algorithms; identifiers and rules for JOSE cryptographic algorithms.
- **JWE:** JSON Web Encryption; JOSE format providing confidentiality and integrity protections according to its algorithms.
- **JWK:** JSON Web Key; a JSON representation of cryptographic key material.
- **JWKS:** a JSON Web Key Set, a collection of JWK values.
- **JWS:** JSON Web Signature; a signed or integrity-protected JOSE representation.
- **JWT:** JSON Web Token; a claims representation that may be carried by JWS or JWE.
- **kid:** key identifier hint in a JOSE header; it does not establish trust.
- **OIDC:** OpenID Connect, an identity layer built on OAuth 2.0.
- **Principal:** the trusted identity and attributes established for a request after verification.
- **Refresh token:** credential presented to an authorization server to obtain new tokens.
- **Resource server:** API that accepts and validates access credentials.
- **Scope:** a named authorization grant or permission understood by an API.
- **Subject (sub):** the identity that a token describes.
- **XSS:** Cross-Site Scripting, where attacker-controlled script executes in a trusted origin.

## Final verification checklist

Before accepting a JWT for a protected operation, confirm:

### Token purpose and trust

- [ ] Token type is expected for this endpoint.
- [ ] Issuer is configured as trusted and iss matches exactly.
- [ ] Audience includes this API and matches expected policy.
- [ ] Key comes from configured trusted material or JWKS.
- [ ] kid is treated only as a key-selection hint.
- [ ] Algorithm is explicitly pinned and compatible with key type.
- [ ] Signature and compact serialization validate.

### Claims and authorization

- [ ] exp is present and valid if policy requires it.
- [ ] nbf and other time policy are checked with small documented clock skew.
- [ ] sub and other required claims are present and well formed.
- [ ] Authorization is checked separately for each route and resource.
- [ ] Token contains only necessary claims and permissions.

### Lifecycle and operations

- [ ] Access-token lifetime and refresh rotation are documented.
- [ ] Logout and revocation semantics are clear.
- [ ] Key rotation and compromised-key procedures are tested.
- [ ] Authorization headers and tokens are redacted from logs.
- [ ] TLS, browser storage, CSRF, and XSS controls match the client design.
- [ ] Dependencies are maintained and negative tests fail closed.

## Review questions

1. Can anyone who sees the token read its claims?
2. Can any client choose a key URL or algorithm?
3. Could this token be accepted by a different API?
4. What happens if the signing key leaks?
5. Can an operator troubleshoot failures without seeing the credential?

### Answers

1. Usually yes for a signed JWS; encoding is not encryption.
2. No. Trust configuration defines keys and accepted algorithms.
3. Audience and token-type validation should prevent unintended reuse.
4. Stop using it, rotate, reject the compromised key, assess affected sessions, and investigate.
5. Yes; record redacted request IDs and failure categories instead.

## Final challenge

Review a JWT integration you know. Find one concrete improvement for token lifetime, audience validation, key storage, browser handling, authorization, or logging. Write the current behavior, the risk, and a test that proves the fix.

### Sample answer

Current behavior accepts any token signed by one shared key and does not check aud. Risk: a token intended for another service could be replayed here. Fix by pinning the algorithm, checking the exact API audience, and adding a test that supplies a correctly signed token with the wrong audience and expects rejection.

## Further reading

- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 7515: JSON Web Signature](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 7516: JSON Web Encryption](https://www.rfc-editor.org/rfc/rfc7516)
- [RFC 7517: JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518)
