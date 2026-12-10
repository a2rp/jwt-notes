# Chapter 018: ECDSA and EdDSA Signatures

## Goals

Recognize two elliptic-curve signature families used with JOSE, learn their key-pair model, and understand why you should let a maintained library perform the cryptography.

## 1. ECDSA

ECDSA is the Elliptic Curve Digital Signature Algorithm. It uses a private key to sign and a public key to verify. In JWA, ES256 refers to ECDSA using the P-256 curve and SHA-256; ES384 and ES512 use corresponding curve and hash profiles defined by the standard.

ECDSA security depends on correct handling of a per-signature secret value, often called a nonce or k. Reusing or poorly generating this value can expose the private key. RFC 8725 recommends deterministic ECDSA signing as described by RFC 6979 where appropriate. Use a library with safe implementations rather than generating signature components yourself.

JWS ECDSA signature representation is defined by JOSE and differs from some cryptographic APIs' DER-encoded signatures. A library handles that conversion; hand conversion is a common source of bugs.

## 2. EdDSA

EdDSA is a signature scheme family based on Edwards-curve techniques. JOSE profiles include Ed25519 and Ed448 through the EdDSA identifier. It also uses a private/public key pair and can be operationally attractive where the platform and identity provider support it.

Do not assume every platform, hardware key service, identity provider, or protocol accepts every algorithm. Select a profile from current provider support and security policy. Pin the allowed algorithm and use the matching public key.

## 3. Compare at a high level

| Property | ECDSA | EdDSA |
|---|---|---|
| Key model | Private signing key, public verification key | Private signing key, public verification key |
| JOSE examples | ES256, ES384, ES512 | EdDSA with a supported curve profile |
| Main caution | Secure nonce handling and JOSE signature encoding | Provider/runtime support and exact profile compatibility |
| Implementation approach | Trusted JOSE library | Trusted JOSE library |

This table is not a recommendation to pick one algorithm universally. Follow current standards, identity-provider configuration, and organizational cryptographic policy.

## 4. Key-use and verification rules

For either family, the verifier should obtain a public key from a trusted issuer configuration, check that the key type and curve match the expected algorithm, and restrict the algorithm through policy. Verify the signature before trusting any claim. Then validate the issuer, audience, time claims, token type, and application-specific requirements.

Never accept a public key embedded in the token as automatically trusted. A header parameter can help locate a key, but trust comes from your configured issuer-to-key relationship.

## 5. Use libraries, not hand-written cryptography

A safe code path should call a maintained JWT/JOSE library's verify function with:

- A public key from a trusted source.
- An explicit algorithm allow-list.
- Expected issuer and audience.
- Required time and token-type validation.

Do not build a signature by hashing strings, do not use an online playground with production tokens, and do not copy private keys into source files. Later chapters introduce library-based verification examples.

## Practice exercise

1. In ES256, which key signs and which verifies?
2. Why can ECDSA nonce mistakes be catastrophic?
3. Does EdDSA support on one computer mean it is supported by every issuer and API?
4. Where should an accepted algorithm list come from?

### Answers

1. The private key signs; the matching public key verifies.
2. The per-signature secret value must be generated safely; reuse or predictability can reveal private signing-key material.
3. No. Support depends on protocol profile, library, platform, hardware, and identity provider.
4. Trusted application or protocol configuration, not the untrusted token header.

## Coding challenge: diagnose an interoperability issue

An issuer publishes an ECDSA public JWK, but your verifier rejects every token with a signature-format error. List two safe next steps; do not suggest changing cryptographic bytes by hand.

### Challenge answer

Check the issuer's documented algorithm and curve profile, and confirm that the installed JOSE library supports that profile and version. Then create a small non-production interoperability test using a standards-compliant library on both sides, verifying key type, algorithm allow-list, and JOSE serialization. Upgrade or configure a maintained library according to its documentation if needed; do not manually reinterpret signature bytes in production code.

## Key takeaways

- ECDSA and EdDSA both use private signing and public verification keys.
- ES256 specifies a particular ECDSA profile; EdDSA support depends on the agreed curve/profile.
- ECDSA nonce correctness and JOSE encoding matter; let a trusted library handle them.
- Pin algorithms and obtain verification keys through trusted configuration.

## Further reading

- [RFC 7518, Section 3.4: ECDSA](https://www.rfc-editor.org/rfc/rfc7518#section-3.4)
- [RFC 8037: CFRG Elliptic Curve Algorithms for JOSE](https://www.rfc-editor.org/rfc/rfc8037)
- [RFC 6979: Deterministic Usage of DSA and ECDSA](https://www.rfc-editor.org/rfc/rfc6979)
- [RFC 8725, Section 3.2: Use Appropriate Algorithms](https://www.rfc-editor.org/rfc/rfc8725#section-3.2)
