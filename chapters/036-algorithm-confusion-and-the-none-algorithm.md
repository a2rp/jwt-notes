# 036. Algorithm Confusion and the none Algorithm

## Learning goals

Recognize algorithm-confusion attacks and configure verification so token metadata cannot weaken your policy.

## The algorithm is a request, not a trust decision

The protected header includes alg. It describes how a token claims to be protected; it does not authorize the verifier to accept that method. The application chooses acceptable algorithms based on trusted configuration and token purpose.

An algorithm-confusion bug occurs when a verifier interprets a token under a different algorithm than intended, sometimes treating a public key as an HMAC secret. Prevent this by pinning allowed algorithms, using keys of the correct type, and separating validation rules by token class.

## Reject unsecured tokens

The none algorithm provides no signature or integrity protection. A token accepted with none can be changed by anyone. Do not accept unsecured JWTs for authentication or authorization unless a narrowly defined protocol explicitly requires them and another integrity mechanism protects the object.

## Safer configuration

- Configure an explicit algorithm allowlist for each token type.
- Match algorithm family and key type: HMAC secret for HS*, public/private key pair for asymmetric algorithms.
- Never let untrusted alg choose a verification implementation.
- Do not reuse one key across unrelated token purposes.
- Test that unsupported algorithms and unsigned tokens are rejected.

## Exercises

1. Why is alg not a verifier policy?
2. What is algorithm confusion?
3. Should a user access token with alg=none be accepted?
4. Name two controls that prevent confusion.

### Answers

1. It is attacker-controlled token metadata; the application defines its trust policy.
2. A verifier accepts or interprets a token using a different cryptographic mode or key meaning than intended.
3. No, not for ordinary authentication or authorization.
4. Pin accepted algorithms and match the key type to that algorithm; also separate token validation rules by purpose.

## Challenge

Your API expects RS256. A token arrives with HS256 and uses the public RSA key bytes as its MAC secret. Describe the correct response and configuration.

### Sample answer

Reject it. Configure the verifier to accept only RS256 for this token type, use the configured RSA public key, and never permit token metadata to switch to HMAC verification.

## Key takeaways

- Header metadata is untrusted until the token is verified.
- Pin algorithms according to application configuration.
- Never accept none for normal access control.
- Keep key types and token purposes separated.

## Further reading

- [RFC 8725, sections 2.1 and 3.1](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 7519, Unsecured JWTs](https://www.rfc-editor.org/rfc/rfc7519#section-6)
