# Chapter 020: Key Rotation, kid, and Trust Boundaries

## Goals

Plan routine signing-key rotation, distinguish it from emergency compromise response, and use the kid header safely.

## 1. Why rotate keys?

Rotation limits the time a single key remains active and allows an organization to replace keys before they age out or after policy changes. Rotation also tests whether services can tolerate multiple keys and a controlled JWKS refresh.

Rotation alone does not make leaked keys safe. If a private signing key is compromised, an attacker may mint tokens that verify until verifiers stop trusting that key. Emergency response may require revocation, key removal, token introspection, forced reauthentication, or another incident-specific action.

## 2. kid is only a selector

A protected header may include kid, a key identifier. It helps the verifier select a public key among keys already trusted for the issuer. It is not a secret and is not a certificate of trust.

Use safe lookup:

1. Resolve the issuer from trusted application configuration and validated token rules.
2. Search that issuer's bounded, trusted key set for the kid value.
3. Check key type, intended use, and allowed algorithm.
4. Verify the signature, then validate the claims.
5. Reject if the key is missing, ambiguous, or incompatible.

Do not interpolate kid into SQL or LDAP. Do not use it as a filesystem path. Do not interpret it as an arbitrary URL. Treat it as bounded untrusted text.

## 3. Routine rotation sequence

A controlled rotation can follow these steps:

1. Generate a new key using the approved key-management process.
2. Publish its public key with a new, unique kid.
3. Wait for verifier caches and metadata discovery to update according to the issuer's policy.
4. Start signing new tokens with the new private key and kid.
5. Keep the old public key published while tokens signed by it might still be accepted, accounting for maximum token lifetime, clock skew, and key-cache behavior.
6. Remove the old public key after the overlap period and verify all services have converged.

Do not reuse a kid for different key material while old tokens or caches may still reference it.

## 4. Emergency compromise differs

When a private key is suspected compromised, waiting for a normal overlap may leave forged tokens usable. Incident responders may need to remove or deny the key quickly and force caches to refresh, while considering availability. Short token lifetimes, monitoring, issuer-side revocation signals, and resource-server deny lists can reduce damage but each adds operational needs.

Document who can declare a compromise, how to rotate keys, how to purge or refresh caches, and how to communicate the change to APIs and clients. Practice the procedure in a non-production environment.

## 5. Protect lookup against abuse

An attacker can send many random kid values. If every unknown value forces a remote JWKS fetch, the API may create a request storm. Use the JOSE library's bounded cache, refresh throttling, and failure behavior. Do not cache an untrusted token's URL as a key source. Log a safe event such as “unknown key id,” not the full bearer token.

## Practice exercise

1. Does kid establish that the corresponding key belongs to a trusted issuer?
2. When should the new public key be published relative to using the new private key?
3. Why should the old public key remain available during ordinary rotation?
4. Is ordinary overlap always acceptable after a confirmed private-key compromise?

### Answers

1. No. Trust comes from the configured issuer and its trusted key set.
2. Publish it first, then allow caches to learn it before signing with its private counterpart.
3. APIs may still need to validate unexpired tokens issued before rotation.
4. No. Emergency compromise response may require immediately rejecting the key and invalidating affected tokens, with availability trade-offs handled deliberately.

## Coding challenge: safe key lookup

A verifier builds a database query by concatenating the token's kid string, then falls back to downloading the jku URL if no row matches. Identify the risks and repair the design.

### Challenge answer

String concatenation risks injection, and fetching a token-controlled jku risks SSRF and arbitrary key trust. Parse kid as bounded data, use a parameterized or in-memory lookup only inside the issuer's configured key set, and refresh only the configured trusted JWKS endpoint with throttling. Reject if no compatible key exists. Validate the signature and claims before making authorization decisions.

## Key takeaways

- Rotate keys with an overlap planned around token lifetime and cache behavior.
- Publish a new public key before signing with its private key.
- Treat kid as an untrusted selector inside a trusted key set.
- Emergency key compromise requires a faster incident-response plan than routine rotation.
- Bound remote refreshes and never follow attacker-selected key URLs.

## Further reading

- [RFC 7517, Section 4.5: Key ID](https://www.rfc-editor.org/rfc/rfc7517#section-4.5)
- [RFC 8725, Section 3.10: Do Not Trust Received Claims](https://www.rfc-editor.org/rfc/rfc8725#section-3.10)
- [RFC 8725, Section 3.12: Mutually Exclusive Validation Rules](https://www.rfc-editor.org/rfc/rfc8725#section-3.12)
