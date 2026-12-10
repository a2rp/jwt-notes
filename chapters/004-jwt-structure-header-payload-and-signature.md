# Chapter 004: JWT Structure: Header, Payload, and Signature

## Goals

Recognize the three-part compact form of a signed JWT and explain what each part is for. This chapter teaches safe inspection only; it does not teach you to trust a token merely because it can be decoded.

## 1. The compact form

A signed JWT in JWS Compact Serialization has this shape:

~~~text
BASE64URL(ProtectedHeader) . BASE64URL(ClaimsSet) . BASE64URL(Signature)
~~~

The periods separate three encoded values. In a real token there are no spaces or line breaks. A commonly seen token begins with eyJ because the Base64url encoding of JSON often starts that way; this visual clue proves nothing about validity.

The format is described by [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) and the signed structure by [RFC 7515](https://www.rfc-editor.org/rfc/rfc7515).

## 2. Protected header

The protected header is a JSON object containing parameters that describe the cryptographic operation and sometimes the token type or key identifier. A simple illustrative header is:

~~~json
{
  "alg": "HS256",
  "typ": "JWT"
}
~~~

The alg value names an algorithm. A verifier must use an application-configured allow-list and a suitable key; it must not let an untrusted token choose arbitrary verification behavior. The typ parameter can help distinguish a kind of token when the application's profile requires it.

A header is not a trusted instruction just because it appears first. Header values are supplied by the token sender.

## 3. Claims set

The second part contains JSON claims. For example:

~~~json
{
  "iss": "https://login.example.test",
  "sub": "user-482",
  "aud": "playlist-api",
  "exp": 2000000000
}
~~~

This data is readable in an ordinary signed JWT. The claims set may contain registered names such as iss, sub, aud, and exp, plus application-defined claims. The receiver decides which claims are required and what they mean.

Do not put secrets in this payload. A signature detects tampering under the chosen key; it does not encrypt the JSON.

## 4. Signature

For the common three-part compact JWS form, the signing input is the ASCII bytes of the first encoded segment, a period, and the second encoded segment:

~~~text
encoded-header.encoded-payload
~~~

The signature segment carries the result of the selected cryptographic operation. With a shared-key MAC, the issuer and verifier share secret key material. With an asymmetric signature, the issuer signs with a private key and the verifier uses the corresponding public key.

If one character in the signed input changes, verification should fail. A verifier still needs to check that the signing key belongs to an expected issuer and that all application rules pass.

## 5. Base64url is representation, not protection

JWT compact serialization uses Base64url encoding for its segments. Base64url uses URL-safe characters and omits padding in the compact representation. Encoding can make data convenient to transport; anyone can decode public data. It is not encryption, hashing, or signature verification.

A developer tool that displays a header and payload is useful for learning and debugging with test data. Pasting a production token into a public web debugger can expose a live credential. Prefer local test tokens and redacted logs.

## 6. Safe inspection sequence

When inspecting a token in a trusted local lab:

1. Split the compact string on periods and confirm there are three non-empty parts for a compact JWS.
2. Decode the first and second pieces as Base64url and parse them as JSON.
3. Read the values only as untrusted input.
4. Verify the token with a trusted library, expected keys, and an explicit algorithm policy.
5. Validate the claims required by the API, such as issuer, audience, and expiry.

A successful step 2 proves only that the segments were decodable and parseable.

## Practice exercise

A token contains three pieces separated by periods. Match each piece to its role:

1. First piece.
2. Second piece.
3. Third piece.

Then answer: if the payload decodes to JSON containing "role": "admin", is the user now an administrator?

### Answers

1. Protected header.
2. Claims set / payload.
3. Signature bytes in encoded form.

No. Decoding does not prove who issued the token, whether the signature is valid, whether it is intended for this API, or whether current policy grants the action. Authorization happens only after validation and a policy check.

## Coding challenge: label a sample

For this teaching string, mark where the header and payload end and where the signature begins. Do not treat it as a valid credential:

~~~text
part-one.part-two.part-three
~~~

### Challenge answer

The first period ends the encoded header. The second period ends the encoded claims set. The bytes after the second period are the encoded signature. The words are placeholders, so this is not a correctly encoded or signed JWT. In a real compact JWS, the signature is calculated for the exact encoded header and payload using the specified operation and key.

## Key takeaways

- A compact signed JWT usually has three Base64url-encoded segments separated by periods.
- The first is a protected header, the second carries claims, and the third carries signature bytes.
- Ordinary signed JWT payloads can be read; they are not encrypted by default.
- The header and payload come from the sender and remain untrusted until verification and claim validation succeed.

## Further reading

- [RFC 7515, Section 3.1: JWS Compact Serialization](https://www.rfc-editor.org/rfc/rfc7515#section-3.1)
- [RFC 7519: JWT](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
