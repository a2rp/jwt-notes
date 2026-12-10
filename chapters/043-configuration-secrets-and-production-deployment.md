# 043. Configuration, Secrets, and Production Deployment

## Learning goals

Prepare JWT validation and signing configuration for real environments without baking secrets into code.

## Separate configuration from code

Use environment-specific configuration for trusted issuer, audience, accepted algorithms, JWKS URL, and key identifiers. The values should be reviewed and deployed as configuration, not discovered from an incoming token.

Store private keys and HMAC secrets in an approved secrets manager or managed key service. Restrict which workloads can use each key. Avoid committing secrets, embedding them in images, printing them during startup, or passing them through command-line arguments visible to other processes.

## Production checklist

- HTTPS at every public hop; secure internal connections as needed.
- Explicit algorithm and key policy.
- Exact issuer and audience checks.
- Required expiration and intended token purpose.
- Bounded JWKS cache and safe refresh behavior.
- Key rotation and compromised-key procedure.
- Redacted logs, metrics, and alerts.
- Clock synchronization and documented skew tolerance.
- Negative integration tests and dependency updates.
- Least privilege for signing and verification identities.

Signing workloads should have access to private keys only when necessary. A verifier usually needs only public keys.

## Exercises

1. Why should a verifier not get its issuer from the token?
2. Which key does a verifier usually need for asymmetric signatures?
3. Name four production checks beyond signature verification.
4. Why should key access be limited?

### Answers

1. The token is untrusted input; its issuer claim must be compared to an issuer configured as trusted.
2. The trusted public key.
3. Issuer, audience, expiry, algorithm, required claims, route permissions, safe JWKS handling, and monitoring are examples.
4. It reduces the impact of compromised workloads and limits who can mint tokens.

## Challenge

Review a deployment where the application image contains a private signing key and disables TLS certificate checks. Propose a remediation.

### Sample answer

Remove and rotate the exposed key; store key material in a secrets manager or managed signing service with restricted access; rebuild the image without secrets; restore proper certificate validation; and add deployment checks, rotation procedure, and tests.

## Key takeaways

- Trust policy is configured out of band.
- Keep signing keys in managed secret storage and limit access.
- Verifiers should use public keys where possible.
- Production readiness includes rotation, observability, transport security, and tests.

## Further reading

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP TLS Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
