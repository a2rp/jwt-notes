# Chapter 016: HMAC Signatures and Shared Secrets

## Goals

Explain how an HMAC-based JWS works, where a shared secret must be protected, and why a MAC is different from a public-key signature.

## 1. What is HMAC?

HMAC is a message authentication code constructed from a cryptographic hash function and a secret key. In a JWT context, HS256 names HMAC using SHA-256. The issuer and every verifier need the same secret key material to create or verify the MAC.

If the protected header and claims are changed, the MAC should no longer verify. A verifier should compare the computed result using a trusted cryptographic library; do not write your own HMAC or JWT verification code.

## 2. Shared-key consequences

Anyone who can verify an HMAC token possesses the key that can also create one. This can be appropriate when a small set of components all belong to one tightly controlled trust boundary. It becomes harder when many independent APIs need verification: distributing the same secret to all of them gives every service token-issuing capability.

With an asymmetric signature, by contrast, verifiers can hold public keys while the issuer keeps the signing key private. Chapter 017 covers that trade-off.

## 3. Key strength and storage

A human password is not a suitable HMAC key. RFC 8725 warns against using memorized passwords directly as MAC keys. For HS256, RFC 7518 specifies a key at least 256 bits long. Generate secret key material using a cryptographically secure random generator, store it in a secret manager or protected deployment configuration, restrict access, and rotate it through a planned process.

Never commit the real secret to Git, place it in a client application, paste it into a public decoder, or write it in application logs. A .env file is not automatically secure; keep it out of version control and protect the host that reads it.

## 4. Safe conceptual flow

An issuer uses a trusted library to create a JWS with the configured HS256 key. A verifier:

1. Selects the key from trusted configuration, not from attacker-controlled data.
2. Allows HS256 only where the profile expects it.
3. Verifies the MAC with the library.
4. Checks issuer, audience, expiry, token type, and required claims.
5. Applies authorization rules after successful validation.

If any step fails, reject the token. Do not fall back to “decode only” or another algorithm.

## 5. Operational trade-offs

A shared secret must be provisioned securely to every verifier. Backups, staging environments, developer machines, and emergency diagnostics can all expand exposure. Use different keys across unrelated environments and applications. If a secret leaks, plan to replace it and reject tokens created with the old key according to your system's rotation policy.

A key identifier can help select among a small configured set during rotation, but an incoming kid is only a lookup hint. It must never cause the service to fetch an arbitrary secret or trust an unapproved source.

## Practice exercise

1. Can an API with the HS256 secret also create a valid token?
2. Is the word "correcthorsebatterystaple" a good JWT HMAC key by itself?
3. What should happen if the HMAC check fails?
4. Does a valid HMAC prove the token's audience is correct?

### Answers

1. Yes. The same shared key verifies and creates MACs, which is why every verifier becomes a potential issuer.
2. No. A human-memorizable password lacks the required cryptographic randomness and can be guessed offline.
3. Reject the entire token and do not authorize the request.
4. No. Audience is a separate claim that must be validated against the API's expected recipient.

## Coding challenge: choose the trust boundary

A company has one identity service and 30 separately managed APIs. Each API must verify access tokens, but only the identity service should issue them. Is one shared HMAC secret a natural fit? Explain a safer key-distribution option.

### Challenge answer

A single shared HMAC secret is risky for this requirement because every API holding it can also mint tokens. An asymmetric signature is often a better fit: the identity service keeps the private signing key, and APIs receive public verification keys from a trusted configured key set. The exact algorithm and key-management profile must follow current provider guidance, and key rotation must be planned.

## Key takeaways

- HS256 is a symmetric MAC: issuers and verifiers share key material.
- Every verifier with the secret can also create tokens.
- Use strong random key material, protected storage, narrow access, and rotation.
- A valid MAC does not replace issuer, audience, expiry, token-type, or authorization checks.

## Further reading

- [RFC 7518, Section 3.2: HMAC with SHA-2](https://www.rfc-editor.org/rfc/rfc7518#section-3.2)
- [RFC 8725, Section 3.5: Ensure Cryptographic Keys Have Sufficient Entropy](https://www.rfc-editor.org/rfc/rfc8725#section-3.5)
- [RFC 8725, Section 3.1: Perform Algorithm Verification](https://www.rfc-editor.org/rfc/rfc8725#section-3.1)
