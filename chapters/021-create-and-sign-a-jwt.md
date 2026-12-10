# Chapter 021: Create and Sign a JWT

## Goals

Create a small signed access-token example with a maintained JOSE library, understand which parts the application sets, and keep signing keys out of source code.

## 1. Use a library for cryptography

Do not build a JWT by joining strings, computing a hash yourself, or writing RSA/ECDSA code. A JWT library handles serialization, signing, and important format details. This course uses the JavaScript module **jose** for examples because its documented API supports signing and verification across several web runtimes. Use the current version compatible with your runtime and check its official documentation before using code in a real project.

Install the package in a practice Node.js project with your chosen package manager. Keep package versions recorded in the lockfile. This chapter's example generates a temporary key pair when the process starts, which makes it suitable for a local demonstration only.

## 2. Sign a short-lived teaching token

Save this as an ES module file in a test project after installing jose:

~~~js
import { generateKeyPairSync } from 'node:crypto';
import { SignJWT } from 'jose';

// Demonstration only: a new key is generated every time this program runs.
// Real services load managed signing keys from protected configuration.
const { privateKey } = generateKeyPairSync('ec', {
  namedCurve: 'prime256v1',
});

const token = await new SignJWT({
  scope: 'playlist:read',
})
  .setProtectedHeader({ alg: 'ES256', typ: 'JWT' })
  .setIssuer('https://login.example.test')
  .setAudience('playlist-api')
  .setSubject('user-482')
  .setIssuedAt()
  .setExpirationTime('5m')
  .sign(privateKey);

console.log(token);
~~~

The private key exists only in this process for the demonstration. The resulting token is useful for learning the format, but it cannot be verified after the process exits because the next run creates a different key pair.

## 3. Understand each builder call

- The constructor receives application-specific claims.
- setProtectedHeader declares a fixed algorithm and type for this issuer profile.
- setIssuer identifies the expected issuer.
- setAudience restricts the intended resource server.
- setSubject identifies the principal within the issuer's namespace.
- setIssuedAt adds iat using the library's time handling.
- setExpirationTime sets a short demo lifetime.
- sign performs the cryptographic operation using the private key.

These setters do not prove the token is valid to a receiver. A verifier needs its own trusted public key, explicit algorithm policy, issuer and audience requirements, and claim validation. See Chapter 022.

## 4. Keep production keys safe

A real issuer should load a managed, stable private key from a protected key-management service or deployment secret mechanism. Do not put a real key literal in source code, a public repository, a client app, a container image, or logs. Do not generate a new signing key on every server restart unless that behavior is deliberately part of a test.

Use a separate key for development and production. Plan rotation and ensure verifiers can obtain the matching public key from a configured trusted source. Restrict which code and operators can use the signing capability.

## 5. What this example does not do

The sample is intentionally small. It does not authenticate a password, decide user permissions, persist sessions, implement refresh tokens, store keys securely, or provide an API route. It demonstrates how a token issuer can sign a claims set. In a real application, use an established identity provider or a complete reviewed design.

## Practice exercise

1. Which item in the example is the signing key?
2. Which value identifies the API that should receive the token?
3. Does the code encrypt the scope claim?
4. Why does the example generate a new key each run?
5. Is the token's five-minute lifetime a universal standard?

### Answers

1. privateKey, returned by the temporary key-pair generator.
2. playlist-api, set as the audience.
3. No. It creates a signed JWS; the payload is readable.
4. To keep the example self-contained without embedding a private key. It also means tokens cannot be verified after the process exits, so the code is demo-only.
5. No. It is an exercise value; real lifetime comes from protocol, provider, and risk requirements.

## Coding challenge: adapt the claims

Change the example's subject to a service identity and change the audience to billing-api. The service should have a narrow permission to read invoices. Write the three changed claims or builder calls.

### Challenge answer

A suitable teaching change is:

~~~js
const token = await new SignJWT({
  scope: 'invoice:read',
})
  .setProtectedHeader({ alg: 'ES256', typ: 'JWT' })
  .setIssuer('https://login.example.test')
  .setAudience('billing-api')
  .setSubject('service-report-worker')
  .setIssuedAt()
  .setExpirationTime('5m')
  .sign(privateKey);
~~~

This changes the token's declared audience, subject, and scope. The billing API must still validate the signature and all required claims, then check whether this service is currently allowed to read the requested invoice.

## Key takeaways

- Use a maintained JOSE library; do not implement JWT cryptography yourself.
- The issuer controls token claims and signs with a protected private key.
- A signed token is not encrypted and is not automatically accepted by any API.
- A generated-per-process key is only for a local example, not a production issuer.
- Verification and authorization are separate steps covered in later chapters.

## Further reading

- [jose: official project and JWT signing documentation](https://github.com/panva/jose)
- [RFC 7515: JSON Web Signature](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 7519: JWT claims](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
