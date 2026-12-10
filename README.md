# JWT Notes

A structured, beginner-friendly learning path for JSON Web Tokens (JWT) and the security practices needed to use them responsibly. The course moves from token fundamentals and claims to signing, validation, client security, protocols, threats, testing, and complete authentication projects.

JWT is a token format, not a complete authentication system. A signed JWT is generally readable by anyone who receives it; a signature helps detect tampering but does not hide the payload. The lessons will make these distinctions explicit and build validation and threat-modeling into the workflow.

## Who this course is for

These notes are for developers learning authentication and API security. Basic HTTP and programming knowledge will help, but the opening chapters introduce the terminology and request flow. Examples will use small, understandable services and explain how to adapt the ideas to a framework.

## How to study

1. Follow the chapters in order; later material relies on claims, signing, and validation introduced earlier.
2. Type and modify examples in a local practice project. Do not use production credentials or real personal data in exercises.
3. Attempt each exercise and challenge before checking its answer when chapter content is added.
4. Treat token decoding as inspection only. Never trust a token until its signature, algorithm, issuer, audience, and time claims have been validated.
5. Check the current documentation for the JWT library and identity provider used in your project. Defaults and APIs can change.

## Course contents

### Foundations
- [Chapter 001: Understand JWT and Why It Exists](chapters/001-understand-jwt-and-why-it-exists.md)
- [Chapter 002: Authentication, Authorization, and Identity](chapters/002-authentication-authorization-and-identity.md)
- [Chapter 003: Sessions, Cookies, and Bearer Tokens](chapters/003-sessions-cookies-and-bearer-tokens.md)
- [Chapter 004: JWT Structure: Header, Payload, and Signature](chapters/004-jwt-structure-header-payload-and-signature.md)
- [Chapter 005: Base64url Encoding and JSON Serialization](chapters/005-base64url-encoding-and-json-serialization.md)
- [Chapter 006: Claims: Registered, Public, and Private](chapters/006-claims-registered-public-and-private.md)
- [Chapter 007: JWT Standards and JOSE Terminology](chapters/007-jwt-standards-and-jose-terminology.md)
- [Chapter 008: JWS, JWE, JWK, and JWA Compared](chapters/008-jws-jwe-jwk-and-jwa-compared.md)

### Claims and Token Design
- [Chapter 009: Registered Claims: iss, sub, aud, and jti](chapters/009-registered-claims-iss-sub-aud-and-jti.md)
- [Chapter 010: Expiration and Time Claims: exp, nbf, and iat](chapters/010-expiration-and-time-claims-exp-nbf-and-iat.md)
- [Chapter 011: Design Minimal, Useful Token Payloads](chapters/011-design-minimal-useful-token-payloads.md)
- [Chapter 012: Access Tokens, ID Tokens, and Refresh Tokens](chapters/012-access-tokens-id-tokens-and-refresh-tokens.md)
- [Chapter 013: Token Lifetime, Clock Skew, and Renewal](chapters/013-token-lifetime-clock-skew-and-renewal.md)

### Signing and Key Management
- [Chapter 014: Signing Versus Encryption](chapters/014-signing-versus-encryption.md)
- [Chapter 015: Choose and Pin an Algorithm Safely](chapters/015-choose-and-pin-an-algorithm-safely.md)
- [Chapter 016: HMAC Signatures and Shared Secrets](chapters/016-hmac-signatures-and-shared-secrets.md)
- [Chapter 017: RSA Signatures and Public-Private Keys](chapters/017-rsa-signatures-and-public-private-keys.md)
- [Chapter 018: ECDSA and EdDSA Signatures](chapters/018-ecdsa-and-eddsa-signatures.md)
- [Chapter 019: JWK and JWKS Key Sets](chapters/019-jwk-and-jwks-key-sets.md)
- [Chapter 020: Key Rotation, kid, and Trust Boundaries](chapters/020-key-rotation-kid-and-trust-boundaries.md)

### Issuing and Validating Tokens
- [Chapter 021: Create and Sign a JWT](chapters/021-create-and-sign-a-jwt.md)
- [Chapter 022: Verify Signatures and Validate Claims](chapters/022-verify-signatures-and-validate-claims.md)
- [Chapter 023: Validate Issuer, Audience, Subject, and Time](chapters/023-validate-issuer-audience-subject-and-time.md)
- [Chapter 024: Bearer Authorization Headers and HTTP Flow](chapters/024-bearer-authorization-headers-and-http-flow.md)
- [Chapter 025: Authentication Middleware and Request Context](chapters/025-authentication-middleware-and-request-context.md)
- [Chapter 026: Map Claims to Roles and Permissions](chapters/026-map-claims-to-roles-and-permissions.md)

### Sessions and Client Security
- [Chapter 027: Refresh Token Rotation and Reuse Detection](chapters/027-refresh-token-rotation-and-reuse-detection.md)
- [Chapter 028: Logout, Revocation, and Deny Lists](chapters/028-logout-revocation-and-deny-lists.md)
- [Chapter 029: Browser Storage, XSS, and CSRF](chapters/029-browser-storage-xss-and-csrf.md)
- [Chapter 030: Mobile Apps, Native Storage, and Deep Links](chapters/030-mobile-apps-native-storage-and-deep-links.md)
- [Chapter 031: TLS, CORS, Cookies, and Secure Transport](chapters/031-tls-cors-cookies-and-secure-transport.md)

### Protocols and Applications
- [Chapter 032: JWT in OAuth 2.0 and OpenID Connect](chapters/032-jwt-in-oauth-2-and-openid-connect.md)
- [Chapter 033: Build a Resource Server and Protect API Routes](chapters/033-build-a-resource-server-and-protect-api-routes.md)
- [Chapter 034: JWT Across Services and API Gateways](chapters/034-jwt-across-services-and-api-gateways.md)
- [Chapter 035: Use JWT Libraries and Read Their Documentation](chapters/035-use-jwt-libraries-and-read-their-documentation.md)

### Threats and Defensive Practice
- [Chapter 036: Algorithm Confusion and the none Algorithm](chapters/036-algorithm-confusion-and-the-none-algorithm.md)
- [Chapter 037: Weak Secrets, Brute Force, and Key Exposure](chapters/037-weak-secrets-brute-force-and-key-exposure.md)
- [Chapter 038: kid Injection, SSRF, and Unsafe Key Lookup](chapters/038-kid-injection-ssrf-and-unsafe-key-lookup.md)
- [Chapter 039: Replay, Token Theft, and Compromised Clients](chapters/039-replay-token-theft-and-compromised-clients.md)
- [Chapter 040: Privacy, Data Minimization, and Token Leakage](chapters/040-privacy-data-minimization-and-token-leakage.md)

### Testing and Operations
- [Chapter 041: Test Valid, Expired, Forged, and Malformed Tokens](chapters/041-test-valid-expired-forged-and-malformed-tokens.md)
- [Chapter 042: Logging, Monitoring, and Safe Diagnostics](chapters/042-logging-monitoring-and-safe-diagnostics.md)
- [Chapter 043: Configuration, Secrets, and Production Deployment](chapters/043-configuration-secrets-and-production-deployment.md)
- [Chapter 044: Troubleshoot Common JWT Failures](chapters/044-troubleshoot-common-jwt-failures.md)

### Projects
- [Chapter 045: Project: Build a Secure Login and Access-Token Flow](chapters/045-project-build-a-secure-login-and-access-token-flow.md)
- [Chapter 046: Project: Add Refresh Rotation and Logout](chapters/046-project-add-refresh-rotation-and-logout.md)
- [Chapter 047: Project: Protect an API Resource Server](chapters/047-project-protect-an-api-resource-server.md)
- [Chapter 048: Capstone: Design, Threat-Model, Test, and Document JWT Auth](chapters/048-capstone-design-threat-model-test-and-document-jwt-auth.md)

### Reference
- [Chapter 049: JWT Glossary and Review Checklist](chapters/049-jwt-glossary-and-review-checklist.md)

## Security principles preview

- Use a well-maintained library and an explicitly allowed algorithm.
- Validate the signature and the claims your application relies on, including issuer, audience, and expiration.
- Keep signing keys and secrets outside source control; plan for rotation and compromise.
- Use short-lived access tokens and carefully designed refresh-token handling where appropriate.
- Do not place passwords, private data, or secrets in a readable token payload.
- Send tokens only over TLS and avoid logging complete tokens.
- Use a session cookie or another architecture when it better fits the application threat model; JWT is not automatically the right choice.

## Standards and further reading

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 7515: JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 7516: JSON Web Encryption (JWE)](https://www.rfc-editor.org/rfc/rfc7516)
- [RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 7518: JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518)
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)

Standards explain the token formats; they do not replace application-specific threat modeling or the security guidance for your framework and identity provider.

## License

These notes are released under the MIT License. See [LICENSE](LICENSE). Third-party libraries, services, and standards remain under their own terms.
