# 041. Test Valid, Expired, Forged, and Malformed Tokens

## Learning goals

Build a negative test suite that proves invalid tokens fail closed and valid tokens still work.

## Test behavior, not just parsing

A decoder test proves only that a string can be parsed. A resource-server test should exercise the full validation and route policy using controlled keys and claims.

| Case | Expected result |
| --- | --- |
| Correct signature, issuer, audience, and time | Accept authentication |
| Expired token | Reject |
| Token signed by an unknown key | Reject |
| Modified payload or signature | Reject |
| Wrong issuer or audience | Reject |
| Unsupported algorithm or none | Reject |
| Missing required exp or sub | Reject if policy requires it |
| Malformed compact token | Reject safely |
| Valid token without route permission | Authentication succeeds, route returns forbidden |
| Key rotation: trusted old/new keys during overlap | Behavior matches documented rotation plan |

Use test-only keys and deterministic fixtures where possible. Never put production private keys or reusable real tokens in tests.

## Test boundaries

Test the verifier separately from authorization policy, then add integration tests for HTTP behavior. Check that errors do not expose raw tokens, key material, or detailed cryptographic internals. Include clock-skew boundary tests and JWKS refresh/unknown-kid behavior.

## Exercises

1. Why should tests include invalid tokens?
2. What is the difference between 401 and 403 test cases?
3. Why use test-only keys?
4. What should a malformed token response avoid revealing?

### Answers

1. Negative tests prove the verifier fails closed instead of accepting unsafe inputs.
2. 401 covers missing/invalid authentication; 403 covers an authenticated principal lacking route permission.
3. To avoid exposing production credentials and to make fixtures safe and repeatable.
4. Raw credentials, key material, and unnecessary low-level validation details.

## Challenge

Create a test plan for a protected GET /reports endpoint requiring reports:read. Include at least six cases.

### Sample answer

Test: valid authorized token gets 200; valid token without reports:read gets 403; expired token gets 401; wrong audience gets 401; forged signature gets 401; malformed bearer header gets 401; and token with unsupported algorithm is rejected. Assert logs redact the token.

## Key takeaways

- Test full verification and authorization behavior.
- Include negative, boundary, rotation, and malformed-input cases.
- Use disposable keys and token fixtures.
- Verify safe errors and redacted logs.

## Further reading

- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
