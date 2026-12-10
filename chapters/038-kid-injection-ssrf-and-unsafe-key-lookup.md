# 038. kid Injection, SSRF, and Unsafe Key Lookup

## Learning goals

Understand why kid is only an untrusted key identifier, and prevent token headers from controlling file paths, URLs, or network destinations.

## Treat kid as a lookup hint

A JWS header may contain kid to help select a key from a trusted key set. The value is attacker-controlled until verification succeeds. It must not be concatenated into a filesystem path, SQL query, shell command, or URL.

A safe verifier chooses only among keys already obtained from a configured trusted JWKS endpoint. It checks that the selected key is compatible with the pinned algorithm and intended issuer. If no matching key exists, reject the token.

## Avoid header-directed network access

Never fetch a jku or x5u URL supplied by an arbitrary token unless the protocol explicitly requires it and you have strict validation. Otherwise, an attacker may cause server-side requests to internal services (SSRF), metadata endpoints, or attacker-controlled hosts.

Configure the issuer and JWKS URI out of band. Restrict network egress, cache keys safely, and refresh only from the configured location. Validate key type, use, algorithm compatibility, and kid uniqueness as applicable.

## Exercises

1. Why is kid untrusted?
2. What can happen if kid is appended to a file path?
3. Why can fetching jku from a token cause SSRF?
4. Where should a JWKS URL come from?

### Answers

1. It is part of the unauthenticated header until the signature has been verified.
2. Path traversal or arbitrary file access may result.
3. The server may be tricked into requesting attacker-selected or internal network addresses.
4. Trusted application/issuer configuration, not arbitrary token input.

## Challenge

A token contains kid=../../config/keys. Describe a safe key-selection process.

### Sample answer

Do not interpret the value as a path. Search only the configured issuer's cached JWKS for an exact kid match; ensure one compatible key matches the pinned algorithm and key use. If none or ambiguous, reject and refresh from the configured endpoint under controlled limits.

## Key takeaways

- Token headers are untrusted before verification.
- kid can select among trusted keys; it cannot create trust in a key source.
- Never build paths, commands, or arbitrary URLs from header values.
- Configure and constrain JWKS retrieval.

## Further reading

- [RFC 8725, section 3.10](https://www.rfc-editor.org/rfc/rfc8725#section-3.10)
- [RFC 7517: JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517)
- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
