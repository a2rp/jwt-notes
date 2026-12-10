# 035. Use JWT Libraries and Read Their Documentation

## Learning goals

Choose a maintained JOSE library, identify the verification options that matter, and avoid implementing cryptography yourself.

## Prefer maintained libraries

JWT/JWS/JWE formats have many edge cases: encoding, algorithm parameters, key parsing, claim semantics, and error handling. Use a well-maintained library for your language. Check its supported algorithms, maintenance status, security advisories, and official documentation. Pin dependencies and update them deliberately.

Do not write your own base64 decoder or signature-verification code for production authentication.

## Example with jose for Node.js

Install the package in a Node.js project:

~~~sh
npm install jose
~~~

A simplified ES256 verification example:

~~~js
import { jwtVerify } from 'jose';

const result = await jwtVerify(token, trustedPublicKey, {
  algorithms: ['ES256'],
  issuer: 'https://issuer.example.test/',
  audience: 'https://api.example.test'
});

if (!result.payload.exp) {
  throw new Error('Missing expiration claim');
}

const subject = result.payload.sub;
~~~

The key must come from the configured trusted issuer or a validated JWKS cache, not from an arbitrary token header or request parameter. This example explicitly pins the algorithm and checks issuer and audience. Add application-specific requirements, such as expiration being present, scopes, and subject rules. Confirm exact behavior against the version you use.

## Documentation checklist

When reading library docs, find answers to these questions:

- Does verification reject unsupported algorithms by default?
- Can you explicitly allow only the algorithm(s) expected by this token type?
- How do you supply trusted keys and safely refresh JWKS?
- Are issuer, audience, and time claims checked?
- Can your application require claims such as exp or sub?
- What errors are returned, and how should they be handled?
- Which versions are supported and how are security fixes delivered?

Never assume a method named decode or verify has all the policy your application needs. Read its contract.

## Exercises

1. Why use a library instead of custom signature code?
2. What does algorithms: ['ES256'] accomplish in the example?
3. Where should trustedPublicKey originate?
4. Why check that exp exists if the library checks expiration when present?

### Answers

1. A maintained library handles cryptographic and format edge cases and receives security fixes.
2. It pins the acceptable algorithm for this validation path.
3. From configured trusted key material or a trusted issuer's JWKS fetched securely and selected safely.
4. Some verifiers validate exp only when included; an application may require the claim to exist.

## Challenge

Review a JWT library's official verification API and write down its defaults for algorithms, issuer, audience, expiration, and missing claims. Then create a checklist for your own token type.

### Sample answer

For an access token, require a pinned algorithm, trusted issuer key, exact issuer, this API's audience, mandatory expiration, and route-specific scope checks. Confirm whether the library enforces each item by default or requires an explicit option.

## Key takeaways

- Use a maintained JOSE library for cryptography and parsing.
- Pin algorithms and configure trusted keys and claim policy.
- Verify the behavior of your exact library version.
- A successful library call may still need application-specific checks.

## Further reading

- [panva/jose JWT verification documentation](https://github.com/panva/jose/blob/main/docs/jwt/verify/functions/jwtVerify.md)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP Software Component Verification Standard](https://owasp.org/www-project-software-component-verification-standard/)
