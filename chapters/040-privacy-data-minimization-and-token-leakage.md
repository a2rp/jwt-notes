# 040. Privacy, Data Minimization, and Token Leakage

## Learning goals

Decide which claims belong in a token, understand why signed payloads are usually readable, and prevent accidental disclosure.

## A signed JWT is not necessarily encrypted

A typical compact JWS payload is Base64URL-encoded, not secret. Anyone who obtains it can decode its JSON. A signature protects integrity and issuer authenticity; it does not hide claims. JWE provides encryption, but even encryption should not be used as an excuse to put unnecessary personal data in a credential.

Use the minimum claims needed by the recipient. Avoid passwords, payment data, health details, full addresses, secrets, and data that changes frequently. Prefer a stable opaque subject identifier and let the API retrieve current profile data from its authoritative store.

## Data persists in unexpected places

Tokens may be copied to proxies, logs, browser extensions, crash dumps, support tickets, screenshots, or monitoring systems. Keep token lifetime and audience narrow, redact Authorization headers, and restrict diagnostic access.

Claims may also be replicated across many services when tokens are forwarded. A privacy review should identify every recipient and retention path.

## Exercises

1. Can a person decode a signed JWT payload?
2. Does a signature make claims confidential?
3. Give two kinds of data that usually should not be in an access token.
4. Why prefer an opaque subject identifier?

### Answers

1. Yes; compact JWS payloads are encoded, not encrypted.
2. No. A signature protects integrity/authenticity, not secrecy.
3. Passwords, payment details, health data, or frequently changing profile data.
4. It minimizes disclosure and lets the system retrieve current details from a controlled source.

## Challenge

A token contains a user's email, full name, home address, role, and 30 feature flags. Propose a smaller design.

### Sample answer

Keep only the required issuer, audience, expiry, stable subject, and minimal authorization scopes/roles. Retrieve profile details and dynamic feature flags from trusted services when needed. Avoid shipping irrelevant personal data to every token recipient.

## Key takeaways

- Base64URL is not encryption.
- Minimize claims and avoid sensitive personal data.
- Tokens can leak into logs and diagnostics.
- Minimize recipients, permissions, and lifetime.

## Further reading

- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
