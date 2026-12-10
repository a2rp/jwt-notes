# Chapter 022: Verify Signatures and Validate Claims

## Goals

Verify a signed JWT with a trusted public key, pin the algorithm, validate issuer and audience, and reject unexpected claims or token types.

## 1. Decoding is not verification

A decoder can display claims without proving who signed them. A verifier must check the cryptographic signature with a key that belongs to the expected issuer. It must then validate the claims required by the API's token profile. If any required operation fails, reject the entire token.

The `jwtVerify` function in the JavaScript JOSE library validates a compact JWS and its JWT claims. Its options support checks such as allowed algorithms, issuer, and audience. See the current official documentation before selecting options for your package version.

## 2. Sign and verify in one safe local demo

This ES module uses a temporary key pair so it can run as a self-contained learning example. Install the current `jose` package in a practice project, use an ES module file, and run it with a supported Node.js version.

~~~js
import { generateKeyPairSync } from 'node:crypto';
import { SignJWT, jwtVerify } from 'jose';

// Demo only: production services load managed keys from protected storage.
const { privateKey, publicKey } = generateKeyPairSync('ec', {
  namedCurve: 'prime256v1',
});

const issuer = 'https://login.example.test';
const audience = 'playlist-api';

const token = await new SignJWT({ scope: 'playlist:read' })
  .setProtectedHeader({ alg: 'ES256', typ: 'JWT' })
  .setIssuer(issuer)
  .setAudience(audience)
  .setSubject('user-482')
  .setIssuedAt()
  .setExpirationTime('5m')
  .sign(privateKey);

const { payload, protectedHeader } = await jwtVerify(token, publicKey, {
  algorithms: ['ES256'],
  issuer,
  audience,
});

if (protectedHeader.typ !== 'JWT') {
  throw new Error('Unexpected token type');
}
if (typeof payload.exp !== 'number') {
  throw new Error('Required expiration claim is missing');
}

console.log('Verified subject:', payload.sub);
console.log('Verified scope:', payload.scope);
~~~

The key pair is generated for this process only. Restarting the program makes a different pair, so an old token cannot be verified with the new public key. In production, use a stable managed signing key and obtain the public key through the configured trusted issuer/JWKS path.

## 3. What the verifier checks

- **Signature:** the exact signed input matches the key and operation.
- **Algorithm allow-list:** this example accepts ES256 only. The token cannot request another algorithm.
- **Issuer:** only the configured login.example.test issuer is accepted.
- **Audience:** the token must be intended for playlist-api.
- **Expiration:** jose checks exp when present; the code also requires that exp exists and is numeric.
- **Token type:** the example requires the expected typ value.
- **Application authorization:** the route must still check whether this subject may read the requested playlist.

The time claim is not the only check. An API may also require nbf, iat, jti, a scope, or a token profile. Add each rule explicitly according to the issuer contract and your library's documented behavior.

## 4. Fail closed

If the signature is invalid, the issuer or audience differs, the token has expired, the algorithm is not allowed, or a required claim has the wrong type, reject the request. Do not continue using decoded data. Do not catch a verification error and retry with a weaker algorithm or a different untrusted key.

Return a generic authentication failure to the client. Detailed internal diagnostics should avoid logging the full token or secret key.

## Practice exercise

1. Why is algorithms: ['ES256'] safer than accepting the header's algorithm automatically?
2. If signature validation succeeds but audience is inventory-api, should playlist-api accept the token?
3. Does jwtVerify in this example decide whether user-482 owns playlist 19?
4. Why does the demo generate the key pair in the same process that verifies the token?

### Answers

1. It pins the verifier to an algorithm chosen by trusted application policy.
2. No. The audience does not match the intended recipient.
3. No. That is an authorization decision requiring application/resource policy.
4. The matching public key is available immediately; a new run creates a different pair. This avoids hard-coded keys but keeps the sample strictly for demonstration.

## Coding challenge: test a bad audience

Change the audience option in jwtVerify to billing-api while leaving the token's audience as playlist-api. Predict what happens and explain why.

### Challenge answer

Verification rejects the token with an audience validation error. Even though the signature is valid, the token was issued for playlist-api and is not intended for billing-api. The caller must not use payload claims after this failure.

## Key takeaways

- Use a trusted JOSE verifier; do not implement signature checks yourself.
- Pin the accepted algorithm and validate trusted issuer and expected audience.
- Require claims and types that your token profile depends on.
- A validated principal still needs an authorization check for each protected action.
- Treat every verification failure as a rejection and avoid logging bearer tokens.

## Further reading

- [jose: jwtVerify documentation](https://github.com/panva/jose/blob/main/docs/jwt/verify/functions/jwtVerify.md)
- [jose: official project documentation](https://github.com/panva/jose)
- [RFC 8725, Section 3: Best Practices](https://www.rfc-editor.org/rfc/rfc8725#section-3)
- [RFC 7519, Section 7.2: Validating a JWT](https://www.rfc-editor.org/rfc/rfc7519#section-7.2)
