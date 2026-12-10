# Chapter 017: RSA Signatures and Public-Private Keys

## Goals

Understand how an asymmetric JWT signature separates token issuance from verification and what must remain secret.

## 1. Two related keys

RSA public-key cryptography uses a key pair. The private key is kept secret and used to sign. The corresponding public key can be distributed to verifiers and used to check signatures. A public key should be authenticated as belonging to the expected issuer; downloading any key is not enough.

For JWT JWS, RS256 is an algorithm identifier for RSASSA-PKCS1-v1_5 using SHA-256. The name is part of the JOSE/JWA algorithm registry. Choose algorithms and key parameters according to the issuer's current profile and cryptographic guidance; do not copy old key sizes from a random tutorial.

## 2. Why asymmetric signatures can help

Imagine an identity service issues tokens for many APIs. If every API needs the same HMAC secret, every API can also mint tokens. With asymmetric signatures, the identity service keeps a private key, while the APIs receive public verification keys. A compromised verifier does not automatically reveal the signing key.

This does not eliminate risk. The private key still needs strong storage and access controls. Verifiers need trusted key distribution, algorithm pinning, audience checks, and safe rotation. A public key can be replaced or redirected in configuration if the trust channel is compromised.

## 3. Simplified signing flow

The issuer creates the encoded protected header and encoded claims set. It signs the required JWS signing input with the private key and places the resulting signature in the token. The API receives the token, selects an approved public key from its trusted issuer configuration, verifies the signature with the allowed algorithm, and validates the claims.

Conceptual view:

~~~text
Identity service: claims + private signing key -> signed JWS
API: signed JWS + trusted public key -> signature verification
~~~

This is not runnable cryptographic code. Use a JOSE library or identity provider; do not implement RSA signatures yourself.

## 4. Protect the private key

Keep private signing keys in a key-management service, hardware security module, or another protected environment appropriate to the deployment. Restrict which process and operators can use the key. Separate development, test, and production keys. Do not commit private keys, place them in frontend JavaScript, or copy them into public container images.

A public key is not secret, but its integrity and ownership matter. Obtain it over a trusted configured path, pin issuer metadata as appropriate, and ensure TLS and issuer discovery rules are correct.

## 5. Key rotation

A service may publish multiple public keys during a rotation window. A token's kid can help locate one key inside a trusted key set. The verifier should:

1. Read kid only as an untrusted selector.
2. Search the configured trusted issuer's key set.
3. Ensure key type and use match the expected signature algorithm.
4. Reject if no allowed key matches or verification fails.

Never trust a kid as proof of ownership and never fetch an arbitrary URL because a token requests it.

## Practice exercise

1. Which key signs an RS256 token?
2. Which key can an API use to verify it?
3. Is the public key secret?
4. Can an API holding only the public key normally create a valid RS256 signature?
5. Does a verified signature automatically prove the token is intended for this API?

### Answers

1. The issuer's private signing key.
2. The matching public verification key.
3. No, but its integrity and association with the trusted issuer must be protected.
4. No. The signing private key is required.
5. No. The API must also validate audience, issuer, time, token type, and application policy.

## Coding challenge: plan a verifier fleet

An identity service signs tokens and many APIs verify them. Describe a key distribution model that lets APIs verify while keeping the signing capability centralized.

### Challenge answer

The identity service keeps its private key in a protected key-management system and publishes the corresponding public key through a configured trusted JWKS endpoint. Each API is configured with the expected issuer and endpoint, caches keys according to the provider's guidance, pins allowed algorithms, selects a matching key by kid only within that trusted set, and validates issuer, audience, expiry, and token profile. During rotation, the issuer publishes old and new public keys for an overlap period, then retires the old key after affected tokens can no longer be accepted.

## Key takeaways

- RSA signatures use a private key to sign and a corresponding public key to verify.
- Asymmetric verification avoids distributing signing capability to every API.
- Public keys need trusted provenance even though they are not confidential.
- Protect private keys, pin algorithms, validate claims, and plan safe key rotation.

## Further reading

- [RFC 7518, Section 3.3: RSASSA-PKCS1-v1_5](https://www.rfc-editor.org/rfc/rfc7518#section-3.3)
- [RFC 7517: JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 8725, Section 3.1: Perform Algorithm Verification](https://www.rfc-editor.org/rfc/rfc8725#section-3.1)
- [RFC 8725, Section 3.10: Do Not Trust Received Claims](https://www.rfc-editor.org/rfc/rfc8725#section-3.10)
