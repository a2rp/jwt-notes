# Chapter 008: JWS, JWE, JWK, and JWA Compared

## Goals

Compare the major JOSE structures in enough detail to choose the right standard and avoid confusing a signed token with an encrypted one.

## 1. JWS: integrity and origin under a key

A JSON Web Signature protects a message using a signature or a message authentication code (MAC). In compact serialization, a common JWS has three segments:

~~~text
protected-header.payload.signature
~~~

For a signed JWT, the payload is the claims set. A verifier checks the cryptographic result with an allowed algorithm and a trusted key. This can show that the protected bytes have not changed and were produced by someone with the relevant key. With a shared MAC key, any verifier holding that key can also create a token; with an asymmetric signature, a public key can verify without granting signing ability.

JWS does not make its payload secret.

## 2. JWE: confidentiality for a recipient

A compact JWE has five segments:

~~~text
protected-header.encrypted-key.initialization-vector.ciphertext.authentication-tag
~~~

The exact role of a segment depends on the JWE algorithms and serialization. A recipient needs the appropriate key-management and content-encryption keys to decrypt and authenticate the encrypted content. A JWE is not automatically proof of which issuer created it. If the system needs both sender authenticity and confidentiality, choose and validate a suitable design, often a signed JWT nested inside an encrypted JWT or another profile specified by the identity system.

Do not invent your own encryption order or algorithm combination. Follow a well-reviewed profile and library.

## 3. JWK and JWKS: describing keys

A JWK describes a cryptographic key using JSON members. A public RSA JWK, for instance, can expose public modulus and exponent values; it should not expose private key parameters. A JWKS groups keys in a JSON object with a keys array.

Simplified example:

~~~json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "signing-key-2026-01",
      "use": "sig",
      "alg": "RS256",
      "n": "public-modulus-placeholder",
      "e": "AQAB"
    }
  ]
}
~~~

This is a teaching sketch, not a usable key: the modulus is a placeholder. Public keys may be published; private key members must remain secret. The key identifier kid helps select among keys in a trusted key set, but it is not itself proof of trust.

## 4. JWA: names and cryptographic operations

The JSON Web Algorithms specification registers algorithm names for JWS signatures, key management, and JWE content encryption. Applications should select a fixed, reviewed set appropriate to their use case. The received token's alg value is data to compare against application policy; it is not permission to enable that algorithm.

## 5. Quick comparison

| Standard | What it represents | Does it hide payload? | Main key question |
|---|---|---|---|
| JWS | Signed or MAC-protected content | No, in the common signed form | Which trusted key verifies it, and who else can sign? |
| JWE | Encrypted content with authentication | Yes, for a recipient with the right key | Who can decrypt, and how are sender and recipient authenticated? |
| JWK | One key described in JSON | Not applicable | Are private members protected and key use constrained? |
| JWKS | A set of JWKs | Not applicable | Did this set come from the configured trusted issuer? |
| JWA | Algorithm identifiers and definitions | Not applicable | Which algorithms does this application allow? |

## Practice exercise

1. Which standard commonly produces a compact signed JWT with three segments?
2. Which compact serialization has five segments?
3. Is kid a secret key or a hint used to identify a key?
4. Does JWE alone always prove who issued the claims?

### Answers

1. JWS.
2. JWE.
3. It is a key identifier, not the key itself. Treat it as untrusted input for lookup.
4. No. Encryption protects content for a recipient, but sender authenticity depends on the construction and profile.

## Coding challenge: design a safe token exchange

A service needs to send confidential claims to a partner and the partner must know that the claims came from the service. Name the properties the design needs and the checks the partner should perform.

### Challenge answer

The design needs confidentiality for the partner and sender authenticity for the service. One possible standards-based pattern is to sign the claims with the service's private signing key and then encrypt the signed object for the partner, using a maintained JOSE implementation and an agreed profile. The partner should decrypt with its appropriate private key, verify the inner signature with the trusted service public key, enforce allowed algorithms, validate issuer, audience, time, type, and required claims, and reject failures. Follow the partner protocol if it specifies a different safe arrangement.

## Key takeaways

- JWS protects integrity/authenticity under a key; ordinary signed payloads remain readable.
- JWE provides recipient confidentiality, but sender trust still needs an explicit design.
- JWK/JWKS represent one key or a key set; only configured trusted sources should provide them.
- JWA names algorithms; application policy must constrain their use.

## Further reading

- [RFC 7515: JWS](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 7516: JWE](https://www.rfc-editor.org/rfc/rfc7516)
- [RFC 7517: JWK](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 7518: JWA](https://www.rfc-editor.org/rfc/rfc7518)
- [RFC 8725, Section 3.1: Algorithm verification](https://www.rfc-editor.org/rfc/rfc8725#section-3.1)
