# Chapter 015: Choose and Pin an Algorithm Safely

## Goals

Select a token algorithm through application policy, not through untrusted token input, and understand why algorithm and key checks must agree.

## 1. What the alg header says

A JWS protected header commonly contains an alg value naming the cryptographic operation, such as an HMAC or signature algorithm. The value is part of the input that the sender supplies. It helps describe how the sender formed the object; it does not grant permission for the receiver to use that algorithm.

A verifier should have an explicit allow-list selected from the application's protocol and security requirements. It must reject algorithms outside that list, and it must check that the key is valid for the selected algorithm. Do not accept “whatever alg appears in the token.”

## 2. Algorithm confusion in plain language

Suppose a verifier is configured for asymmetric public-key signatures, but it trusts the token header to switch to a symmetric MAC mode. If the library or application treats the public key bytes as a shared secret, an attacker may be able to calculate a MAC using public information. This class of bug is why the algorithm must be pinned and the key's intended use enforced.

A strong algorithm used with the wrong key or trust policy is still an unsafe system. Do not reuse one key across unrelated algorithms or token types unless the profile explicitly and safely defines that use.

## 3. Pseudocode for a pinned verifier

This is illustrative pseudocode; option names vary by library:

~~~text
verify token using trusted issuer key
allow only the algorithm configured for this key
require issuer = https://login.example.test
require audience = orders-api
require expiration and the application's access-token profile
reject every verification or claim-validation error
~~~

The configured algorithm comes from application configuration or a trusted protocol profile, not from a user-controlled request or arbitrary token header. A real library should expose an explicit algorithms option or an equivalent constrained API.

## 4. Choosing a suitable algorithm

Algorithm selection depends on the identity provider, key distribution, platform support, performance needs, and current cryptographic guidance. Symmetric MACs can be operationally simple within a tightly controlled issuer-verifier boundary, but every verifier with the shared secret can also sign. Asymmetric signatures are often useful when many APIs verify tokens but only the identity service should issue them.

Use the provider's supported, documented algorithm profile and a maintained JOSE library. Review current cryptographic guidance before deployment because algorithm recommendations can change. Do not choose a weaker or obsolete algorithm merely because an example uses it.

## 5. Reject ambiguity

A secure profile should define:

- Allowed algorithms and compatible key types.
- Expected issuer and key source.
- Expected audience and token type.
- Required claims and their types.
- Behavior for missing, unknown, or unsupported header values.

If the token uses an unknown alg, an unsupported critical header, or an unexpected key identifier, reject it. Avoid fallback logic such as “try another algorithm until something verifies.”

## Practice exercise

1. Should the verifier accept any algorithm requested by the incoming header?
2. If a public verification key is configured for an asymmetric signature, should the same bytes be silently reused as an HMAC secret?
3. Where should the allowed-algorithm policy come from?
4. What should happen when the token says alg=UNKNOWN?

### Answers

1. No. The verifier uses an explicit application allow-list.
2. No. Key type and intended use must match the configured algorithm; do not enable cross-mode fallback.
3. Trusted application configuration or a specified protocol profile.
4. Reject the token before authorizing a request.

## Coding challenge: review pseudo-code

A developer's verifier reads the header algorithm, looks up a key using kid, then tries that algorithm. If verification fails, it retries with HS256 and the same key bytes. Name two problems and state the correction.

### Challenge answer

First, attacker-controlled alg chooses verification behavior. Second, the fallback can mix key types and create algorithm-confusion risk. Configure a specific allow-list and algorithm per trusted issuer/key, use a proper trusted key source, and fail closed on any algorithm or verification mismatch. Do not retry with a different algorithm.

## Key takeaways

- alg describes the sender's operation; the receiver must independently allow or reject it.
- Pin algorithms in trusted configuration and match each algorithm to a suitable key.
- Do not reuse key bytes across incompatible algorithms or attempt fallback verification.
- Verify issuer, audience, token type, and claims in addition to cryptographic validity.
- Recheck current cryptographic guidance and provider requirements before deployment.

## Further reading

- [RFC 8725, Section 3.1: Perform Algorithm Verification](https://www.rfc-editor.org/rfc/rfc8725#section-3.1)
- [RFC 7515, Section 5.2: Validate the JWS](https://www.rfc-editor.org/rfc/rfc7515#section-5.2)
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518)
