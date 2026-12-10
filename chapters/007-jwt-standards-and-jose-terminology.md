# Chapter 007: JWT Standards and JOSE Terminology

## Goals

Understand how JWT relates to the larger JOSE family and recognize the standards that describe tokens, signatures, encryption, keys, and algorithms.

## 1. JOSE is the family name

JOSE means **JavaScript Object Signing and Encryption**. Despite the name, JOSE is a set of web security formats and algorithms that are not limited to JavaScript. JWT is one member of this family. The names sound similar, so learn the job each format performs.

| Name | Full name | Main purpose |
|---|---|---|
| JWT | JSON Web Token | Represents claims as a JSON-based token |
| JWS | JSON Web Signature | Represents integrity-protected or signed content |
| JWE | JSON Web Encryption | Represents encrypted content |
| JWK | JSON Web Key | Represents cryptographic key material as JSON |
| JWKS | JSON Web Key Set | Represents a set of JWKs |
| JWA | JSON Web Algorithms | Registers algorithm identifiers and their definitions |

## 2. How the pieces fit

A JWT claims set can be carried in a JWS structure or a JWE structure. A common compact JWT is a signed JWS: it provides integrity protection and issuer authentication when the verifier trusts the signing key. It does not hide the payload.

A JWE protects confidentiality for a recipient who has the appropriate decryption key. Encryption alone does not necessarily prove who created the message; the application must choose a construction and validation profile that provides the required properties. A nested JWT may combine encryption and signing, but each layer must be validated correctly.

A JWK represents a key. A JWKS is an object containing a keys array. An application may publish public verification keys at a known endpoint so multiple APIs can verify signatures. A verifier must obtain keys only from a configured trusted issuer; it should not fetch an arbitrary location just because an incoming token names one.

## 3. Algorithm identifiers

JWA defines identifiers such as HMAC-based signature algorithms and asymmetric signature algorithms. An algorithm name is not a trust decision. The application must configure which algorithms it accepts, ensure keys are appropriate for those algorithms, and use a maintained library.

For example, HS256 is an HMAC-SHA-256 algorithm identifier. It is a symmetric MAC: both issuer and verifier need the shared secret, so every verifier capable of validating can also create tokens. An asymmetric algorithm such as RS256 uses different private and public keys: the issuer signs with the private key while verifiers can use a public key. We compare these choices in later chapters.

## 4. Compact and JSON serializations

JWS and JWE have defined serializations. A compact JWS is easy to carry as a short string, often three dot-separated segments. JSON serializations can support more complex protected and unprotected headers or multiple recipients. Most introductory application examples use compact form, but do not assume every JOSE object has the same number of parts.

The token's format is determined by its actual serialization and protection. Do not identify “encrypted” just by looking at a long opaque string; use the correct library operation and key management profile.

## 5. Standards to consult

- RFC 7519 defines JWT.
- RFC 7515 defines JWS.
- RFC 7516 defines JWE.
- RFC 7517 defines JWK.
- RFC 7518 defines JWA.
- RFC 8725 gives security best practices for JWT deployments.

These standards describe formats. Your organization still needs an application profile: required claims, issuer, audience, algorithm policy, key ownership, and behavior when a check fails.

## Practice exercise

Match each need to the most relevant format.

1. Represent a public signing key as JSON.
2. Carry a set of claims with a standard JWT representation.
3. Protect content so an intended recipient can decrypt it.
4. Represent a signed message and its integrity protection.
5. List several JSON Web Keys together.

### Answers

1. JWK.
2. JWT.
3. JWE.
4. JWS.
5. JWKS.

## Coding challenge: choose the right term

A teammate says, “We use JWT so our payload is encrypted.” Rewrite this statement accurately for the common three-part signed token.

### Challenge answer

“We use a JWT carried as a compact JWS. It is signed, so a verifier can check integrity and the expected issuer's signing key, but its payload is readable. If confidentiality is required, we need an appropriate encryption design such as JWE, and we must still authenticate the sender and validate the application profile.”

## Key takeaways

- JWT is part of JOSE; JWS, JWE, JWK, JWKS, and JWA have distinct jobs.
- A typical three-part token is a signed JWS carrying JWT claims, not an encrypted token.
- A key set must come from a trusted, configured issuer.
- Standards define formats; applications define acceptance and trust rules.

## Further reading

- [RFC 7519: JWT](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 7515: JWS](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 7516: JWE](https://www.rfc-editor.org/rfc/rfc7516)
- [RFC 7517: JWK](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 7518: JWA](https://www.rfc-editor.org/rfc/rfc7518)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
