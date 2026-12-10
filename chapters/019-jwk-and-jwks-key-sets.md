# Chapter 019: JWK and JWKS Key Sets

## Goals

Read the purpose of JWK and JWKS, identify common metadata fields, and design a safe public-key discovery path.

## 1. JWK describes a key

A JSON Web Key (JWK) is a JSON representation of cryptographic key material. Its members depend on the key type. For example, an RSA public key can include kty, n, and e. A private RSA JWK has additional private members and must be protected as secret key material.

A simplified public JWK might look like this:

~~~json
{
  "kty": "RSA",
  "kid": "key-2026-a",
  "use": "sig",
  "alg": "RS256",
  "n": "modulus-placeholder",
  "e": "AQAB"
}
~~~

The modulus above is deliberately a placeholder, so this is not an actual usable key. The kid helps distinguish keys. use and alg can describe intended use or algorithm. A verifier should still enforce its own allowed profile and key requirements.

## 2. JWKS groups keys

A JSON Web Key Set (JWKS) is an object with a keys array. An issuer can publish public verification keys so resource servers can find the correct key during normal operation and rotation.

~~~json
{
  "keys": [
    { "kty": "RSA", "kid": "key-2026-a", "use": "sig", "alg": "RS256", "n": "placeholder", "e": "AQAB" },
    { "kty": "EC", "kid": "key-2026-b", "use": "sig", "crv": "P-256", "x": "placeholder", "y": "placeholder" }
  ]
}
~~~

This is a teaching sketch, not valid complete key material. A real JWKS can contain keys with different identifiers and types. The verifier must find a key compatible with the configured algorithm and issuer.

## 3. Trust the configured issuer, not the token's URL

A verifier should learn the expected issuer and JWKS endpoint from trusted configuration or a validated protocol discovery process. A token may contain kid to help select a key within that trusted set. It may also contain URL-related JOSE headers such as jku, but blindly following a URL supplied by an attacker can create server-side request forgery or data-exfiltration risks.

Safe rules:

- Do not let an incoming token choose an arbitrary JWKS URL.
- Use a configured issuer and an allow-listed endpoint.
- Fetch keys over HTTPS and validate the issuer metadata according to the protocol.
- Restrict outbound requests and do not send credentials to a token-provided URL.
- Treat kid as a selector, not as proof of key ownership.

## 4. Cache and rotate keys

Fetching the JWKS on every request is inefficient and can make the API depend on network availability. JOSE libraries commonly provide caching and key-resolution utilities. Follow the provider's cache headers and library guidance, and design for key rotation:

1. Publish a new public key before signing with its private counterpart.
2. Begin issuing tokens with the new key and kid.
3. Keep the old public key available while valid old tokens may still arrive.
4. Remove the old public key after the accepted lifetime and rotation overlap, unless an incident requires faster revocation.

Unknown kid can trigger a controlled refresh of the configured key set; it must not trigger unlimited network requests or arbitrary URL fetches.

## 5. Never publish private key material

Public JWKS endpoints must contain only public members. Do not expose private RSA values, symmetric key member k, or private EC/OKP values. Protect backups and deployment systems that hold private keys. Separate signing keys by environment and use a key-management service where appropriate.

## Practice exercise

1. What does JWKS contain?
2. Is kid secret?
3. Should a verifier fetch the URL in a token's jku header without restrictions?
4. Which RSA member values must never be published as a public verification key?
5. Why can an issuer keep old public keys during rotation?

### Answers

1. A JSON object containing a set of JWKs in its keys array.
2. Usually not; it is an identifier, but it must be handled safely as untrusted input.
3. No. Use the configured trusted issuer endpoint and guard against SSRF.
4. Private key members, including the private exponent and other private CRT parameters.
5. Verifiers may need them to validate still-valid tokens signed before the rotation completed.

## Coding challenge: design trusted key resolution

An API receives a token with kid=key-7 and jku=https://attacker.example/keys.json. Describe how it should choose a verification key.

### Challenge answer

Ignore the attacker-selected jku as an authority. Use the API's configured issuer and trusted discovery/JWKS endpoint, retrieve or read its cached key set, and select a compatible public key with kid=key-7. Confirm the key type/use and allowed algorithm, verify the signature, then validate issuer, audience, time, token type, and required claims. If no matching key exists, reject and perform at most a controlled refresh of the configured JWKS.

## Key takeaways

- JWK describes one key; JWKS contains a set of keys.
- Public key metadata may be shared; private and symmetric key values must remain secret.
- kid helps select a key but does not establish trust.
- Resolve keys through a trusted, configured issuer source and plan caching and rotation.

## Further reading

- [RFC 7517: JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 7517, Section 5: JWK Set Format](https://www.rfc-editor.org/rfc/rfc7517#section-5)
- [RFC 8725, Section 3.10: Do Not Trust Received Claims](https://www.rfc-editor.org/rfc/rfc8725#section-3.10)
- [OpenID Connect Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)
