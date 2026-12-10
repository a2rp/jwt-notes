# Chapter 014: Signing Versus Encryption

## Goals

Explain what a signature or MAC protects, what encryption protects, and why neither operation alone answers every trust question.

## 1. Three security properties to separate

When a token crosses a network, ask three different questions:

1. **Confidentiality:** Can an unintended reader learn the content?
2. **Integrity:** Can a recipient detect that the content changed?
3. **Origin/authenticity:** Can the recipient connect the content to a trusted issuer or key holder?

TLS protects a connection between network peers. Token-level signing or encryption protects a token object according to a different key and processing model. The application may need one or both layers.

## 2. Signing and MACs

A digital signature is produced with a private signing key and checked with a corresponding public key. A keyed message authentication code (MAC) is produced and checked with a shared secret. Both can detect changes under their cryptographic assumptions.

A verifier only gets meaningful origin assurance if it knows that the verification key belongs to the expected issuer. If an attacker can replace both the token and the trusted key configuration, signature verification does not save the system. Keep trust anchors and key-discovery rules outside attacker control.

A signed JWS payload is normally readable. For example, the header and claims can be Base64url-decoded even when the signature is strong. If someone changes a signed claim, a correct verifier should reject the token because the signature no longer matches.

## 3. Encryption

Encryption makes content readable only to parties with the appropriate decryption capability. A JWE protects content for intended recipients under the chosen key-management and content-encryption algorithms. Encryption does not automatically prove who created the content: anyone with the recipient's public encryption key may be able to create ciphertext for that recipient. The recipient may therefore need a signature or another authenticated protocol to establish sender identity.

Use authenticated encryption and a vetted implementation. Do not invent an algorithm, reuse a nonce incorrectly, or build your own token encryption format.

## 4. A simple example

A support service wants to send a private claim to a partner API and the partner needs to know that the claim came from the support service. A conceptual design can sign with the support service's private key and encrypt the signed object to the partner's public key. The partner decrypts with its private key, then verifies the support service's signature with a trusted public key, and validates issuer, audience, expiry, and token type.

This is only an educational pattern. Real systems should follow a specified JOSE profile or identity-provider protocol. Nested formats have ordering and validation requirements.

## 5. Common mistakes

- “It is signed, so nobody can read it.” False: signing is not encryption.
- “It is encrypted, so we know who sent it.” Not necessarily: encryption to a recipient does not inherently identify the sender.
- “The signature is valid, so this issuer is trusted.” Not unless the key has been bound to the expected issuer through trusted configuration.
- “The token is protected, so transport security is optional.” No. Use HTTPS for API requests and protect credentials in transit.
- “If the payload is sensitive, encrypting it is always the best answer.” First ask whether the data needs to be in the token at all.

## Practice exercise

For each property, choose signing, encryption, or trusted key configuration.

1. Hide claims from someone who intercepts a token.
2. Detect a modified payload.
3. Know that a public key belongs to the expected issuer.
4. Prevent an API client from reading a normal signed JWT payload.

### Answers

1. Encryption, with the appropriate recipient key and protocol.
2. Signature or MAC verification.
3. Trusted issuer-to-key binding and secure key distribution.
4. A normal signed JWT does not do that. Use a suitable encryption design if confidentiality is required, or keep the data out of the token.

## Coding challenge: fix a security review comment

A developer writes: “The token uses RS256, therefore the email address inside it is private.” Correct the statement and propose a safer approach if the email is sensitive.

### Challenge answer

RS256 is a signature algorithm; it does not encrypt the JWT claims. Anyone who obtains an ordinary signed token can decode the email. Prefer omitting the email and using a stable subject reference with an authorized profile lookup. If a protocol genuinely requires confidentiality in transit at the token-object layer, use a specified JWE design with trusted recipient keys and still protect the connection with TLS.

## Key takeaways

- Signing/MACs support integrity; encryption supports confidentiality.
- Origin trust depends on key ownership and configuration, not just a “valid” crypto operation.
- Encryption to a recipient does not necessarily authenticate the sender.
- A signed JWT payload is readable; omit sensitive data unless a well-defined need exists.
- Continue using TLS and a maintained JOSE library.

## Further reading

- [RFC 7515: JSON Web Signature](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 7516: JSON Web Encryption](https://www.rfc-editor.org/rfc/rfc7516)
- [RFC 8725, Section 2.4: Token Information Disclosure](https://www.rfc-editor.org/rfc/rfc8725#section-2.4)
- [RFC 8725, Section 3.3: Validate All Cryptographic Operations](https://www.rfc-editor.org/rfc/rfc8725#section-3.3)
