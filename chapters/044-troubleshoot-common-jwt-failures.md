# 044. Troubleshoot Common JWT Failures

## Learning goals

Use a safe diagnostic sequence for common JWT validation errors without weakening security to make a failing request pass.

## A disciplined debugging order

1. Confirm the request sends exactly one correctly formatted Bearer credential.
2. Check token structure and size limits; do not paste production tokens into online decoders.
3. Identify the expected token type and intended API audience.
4. Check the configured issuer and key source.
5. Confirm the key matches the pinned algorithm and key ID.
6. Check system clock, exp, nbf, and the documented clock-skew tolerance.
7. Check required claims and route scopes/permissions.
8. Inspect a redacted server-side reason category and request ID.

Never solve an issuer, audience, or signature failure by disabling validation in production.

## Common symptoms

- **Invalid signature:** wrong key, wrong token, changed bytes, or algorithm/key mismatch.
- **Unknown kid:** stale JWKS cache, rotated key not published, wrong issuer, or untrusted token.
- **Expired/not yet valid:** token lifetime ended, clock is wrong, or nbf is in the future.
- **Audience mismatch:** token was minted for a different API or client.
- **401 but token is valid elsewhere:** the other service may use different issuer/audience policy.
- **403:** authentication succeeded but route permission is missing.
- **Works locally, fails in production:** configuration, clocks, proxy/header handling, key cache, or environment secrets differ.

## Exercises

1. A token has a valid signature but the wrong aud. Accept it?
2. What does 403 usually indicate?
3. Why should you avoid sharing production tokens with an online decoder?
4. What should you check after an unknown-kid error?

### Answers

1. No. It is not intended for this API.
2. The principal authenticated but does not have the required permission.
3. The token may be copied, retained, or exposed by the external service.
4. Check configured issuer/JWKS, cache refresh, rotation publication, and whether the token is trusted.

## Challenge

A production service returns 401 after a signing-key rotation; another service still accepts the token. List likely causes and a safe response.

### Sample answer

Compare issuer, audience, accepted algorithms, JWKS cache and key publication, clock, and token type across services. Restore the documented key overlap or refresh configuration safely; do not accept arbitrary keys or disable signature checks. Record only redacted diagnostics.

## Key takeaways

- Debug one validation layer at a time.
- A token valid for one API may be wrong for another.
- 401 and 403 describe different failure layers.
- Never weaken production verification as a shortcut.

## Further reading

- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 7517: JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517)
