# 042. Logging, Monitoring, and Safe Diagnostics

## Learning goals

Record useful authentication events without recording bearer credentials, and design alerts that help operators respond.

## Log events, not secrets

Useful security events may include request ID, service, route, timestamp, outcome category, issuer/key ID where safe, and a privacy-reviewed subject identifier. Never log the full JWT, Authorization header, signing keys, refresh tokens, or sensitive claims.

Even identifiers can be personal data. Apply access controls, retention limits, and an approved pseudonymization strategy. Redact credentials at ingress and verify redaction in tests.

## Monitor useful signals

Consider alerts for unusual invalid-token rates, repeated unknown-kid attempts, sudden signature failures, JWKS refresh failures, unexpected issuer/audience values, abnormal token-use patterns, and key rotation errors. Avoid alerting on every single malformed request; rate-limit and aggregate to control noise.

Diagnostics should distinguish internal causes for authorized operators while returning generic, safe errors to callers. Ensure logs themselves are protected and tested.

## Exercises

1. Why is logging a raw token dangerous?
2. Name three useful signals that do not require a raw token.
3. Why should logs have retention and access controls?
4. Should clients receive raw cryptographic errors?

### Answers

1. Logs are copied and searched widely; a token in logs can be replayed by anyone who obtains it.
2. Request ID, failure category, route, timestamp, configured issuer, or a privacy-reviewed subject reference.
3. Logs may contain sensitive operational or identity data.
4. No. Return safe generic errors; keep actionable details in protected diagnostics.

## Challenge

Design a structured event for a rejected token without including the credential.

### Sample answer

Record timestamp, request ID, route, outcome=authentication_rejected, reason_category=audience_mismatch, service, and a privacy-reviewed client identifier. Exclude the token, authorization header, payload, signature, and secrets.

## Key takeaways

- Redact credentials before they reach logging systems.
- Log minimal, structured outcome data.
- Protect and expire logs.
- Separate safe client errors from protected operator diagnostics.

## Further reading

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [RFC 6750: OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
