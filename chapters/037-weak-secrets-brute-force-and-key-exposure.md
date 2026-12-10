# 037. Weak Secrets, Brute Force, and Key Exposure

## Learning goals

Understand why weak HMAC secrets are dangerous, how to protect signing keys, and how to respond when a key is exposed.

## HMAC security depends on secret strength

With an HMAC algorithm such as HS256, any party that can verify with the shared secret can also create valid tokens. A short password or predictable phrase can be guessed offline when an attacker obtains a token and tests candidate secrets.

Generate high-entropy random secrets with a cryptographic random generator. Do not use a human password, project name, date, or source-code constant. Never publish signing secrets in a repository, container image, client app, issue, or log.

For asymmetric signing, the issuer keeps the private key secret and distributes the public key for verification. Protect private keys using a secrets manager or managed key service, restrict access, and audit key use.

## If a key leaks

1. Treat tokens signed by that key as potentially forgeable.
2. Stop using the compromised key for new tokens.
3. Publish/configure a replacement key and rotate safely.
4. Reject the compromised key; invalidate affected sessions or credentials as appropriate.
5. Review access logs, deployments, secret access, and repository history.
6. Remove the leaked value from current files, but remember history and copies may remain.
7. Document the incident and add controls to prevent recurrence.

Deleting a secret from the latest commit does not make the old secret safe. Assume it has been copied.

## Exercises

1. Why can weak HMAC secrets be attacked offline?
2. In an HMAC system, who can mint tokens?
3. What should happen after a signing private key leaks?
4. Why is deleting a leaked secret from the current file insufficient?

### Answers

1. An attacker with a captured token can test candidate secrets against its MAC without contacting the issuer.
2. Every party that possesses the shared secret.
3. Stop signing with it, rotate to a new key, reject the compromised key, and investigate/invalidate affected tokens.
4. Git history, forks, caches, logs, or copies may still contain it; treat it as exposed.

## Challenge

A shared HS256 secret was committed to a public repository for two days. Make a response checklist.

### Sample answer

Assume compromise. Generate a strong new secret in the approved secret manager; deploy verification/signing changes in a controlled rotation; stop accepting the old key; revoke or expire affected tokens; inspect access and deployment logs; remove the secret from repository history if appropriate; and add secret scanning plus review controls. Do not paste the key into an incident ticket.

## Key takeaways

- HMAC verification keys are also minting keys.
- Use cryptographically random secrets with adequate entropy.
- Keep signing material outside source control and clients.
- A leaked key requires rotation and investigation, not just deletion.

## Further reading

- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [OWASP Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html)
