# Chapter 005: Base64url Encoding and JSON Serialization

## Goals

Understand how JWT compact segments represent JSON bytes, how Base64url differs from ordinary Base64, and why decoding is not a security check.

## 1. Start with JSON, then bytes

A JSON object is text. For example:

~~~json
{"x":1}
~~~

A JWT implementation serializes JSON as UTF-8 bytes, then encodes those bytes using Base64url. In a compact signed token, the encoded header and encoded payload are separated by a period. The signature is a cryptographic output, not another JSON object in general.

A tiny example: the UTF-8 text {"x":1} can be represented in unpadded Base64url as eyJ4IjoxfQ. This example is only an encoding demonstration. It has no signature and is not a token you should accept.

## 2. Base64url alphabet

Ordinary Base64 uses plus and slash characters and commonly ends with one or two equals signs as padding. Base64url uses hyphen instead of plus and underscore instead of slash; compact JWT serialization omits trailing padding. The encoding maps bytes into printable characters. Anyone can reverse that mapping.

This is like writing a number in a different numeral system: the representation changes, but the information is not hidden. Never treat the encoded payload as confidential.

## 3. Encode and decode as a learning exercise

Conceptually, encoding works like this:

1. Serialize the JSON value as UTF-8 text.
2. Turn that text into bytes.
3. Base64-encode the bytes.
4. Apply the URL-safe character substitutions and remove padding for compact form.

Decoding reverses those representation steps, then parses the resulting UTF-8 JSON. A robust parser must reject malformed input safely. Real JWT libraries should handle serialization and cryptography; do not implement signing or verification by concatenating strings yourself.

For manual inspection of a non-sensitive classroom value:

- Encoded segment: eyJ4IjoxfQ
- Decoded JSON text: {"x":1}
- Security conclusion: none. This only demonstrates reversible encoding.

## 4. JSON pitfalls

JSON defines values such as strings, numbers, booleans, arrays, objects, and null. JWT claims are represented as JSON values, so producer and consumer must agree on types and meanings.

For example, these are different values:

~~~json
{"exp":2000000000}
~~~

~~~json
{"exp":"2000000000"}
~~~

The first exp is a number; the second is a string. An application should use a conforming JWT library and define the expected type and claim rules. Avoid ambiguous or duplicate object member names: different parsers may handle duplicates differently, which can create inconsistent security decisions.

UTF-8 matters. If a claim includes a non-English name, the JSON text must be encoded consistently. A correct implementation should rely on standards-compliant UTF-8 and JSON handling rather than guessing how characters map to bytes.

## 5. Safe local decoding

Decoding may help answer “what did this test token say?” It must never answer “should I grant access?” The latter requires signature verification and application validation. Treat decoded header fields such as alg and kid as attacker-controlled until a trusted verifier has processed them under strict policy.

Do not send real tokens to online decoder sites. Tokens can be live credentials, even when the payload looks harmless.

## Practice exercise

1. Does Base64url provide encryption?
2. What does the example eyJ4IjoxfQ decode to?
3. Are the numeric exp and string exp values identical JSON types?
4. If a JWT decoder displays sub=user-482, has the issuer been verified?

### Answers

1. **No.** It is a reversible encoding.
2. The JSON text {"x":1}.
3. **No.** One value is a number and the other a string.
4. **No.** Displaying a claim proves only that the segment decoded and was parsed. Verify the token before trusting claims.

## Coding challenge: encode versus protect

A learner base64url-encodes the text "my-password" and says, “Now it is safe to put in the JWT.” Correct the explanation in two sentences.

### Challenge answer

Base64url is reversible, so anyone who sees the token can recover the password. Never put passwords or other secrets in an ordinary signed JWT; if confidentiality is a real requirement, choose an appropriate encryption design and still avoid storing unnecessary sensitive data in tokens.

## Key takeaways

- JWT segments represent UTF-8 bytes using Base64url.
- Base64url changes representation but does not provide confidentiality or integrity.
- JSON value types matter; a number and a numeric-looking string differ.
- Decode for local inspection only; rely on a trusted library for verification and validation.

## Further reading

- [RFC 7515, Section 2: Terminology](https://www.rfc-editor.org/rfc/rfc7515#section-2)
- [RFC 7519, Section 7.2: Validating a JWT](https://www.rfc-editor.org/rfc/rfc7519#section-7.2)
- [RFC 8725, Section 2: Threats](https://www.rfc-editor.org/rfc/rfc8725#section-2)
