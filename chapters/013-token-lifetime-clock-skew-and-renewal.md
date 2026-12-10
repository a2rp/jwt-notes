# Chapter 013: Token Lifetime, Clock Skew, and Renewal

## Goals

Choose token lifetimes deliberately, understand how expiry interacts with renewal, and reason about the trade-off between user experience and exposure.

## 1. Lifetime is a risk decision

A short-lived access token limits how long a stolen copy can be useful without another successful authorization step. It can also make frequent renewal necessary and increase load on an identity provider. A longer-lived token reduces renewal traffic but increases the period in which a stolen token or stale permission may remain accepted.

There is no universal “correct” access-token lifetime. The issuer, client type, resource sensitivity, online/offline needs, revocation mechanism, and provider protocol all matter. Use the identity provider's documented policy and your threat model rather than copying a number from an unrelated application.

## 2. Access lifetime and refresh lifetime are different

An access token is used at the resource server and should generally be limited to its intended purpose. A refresh token is used to obtain a new access token and may live longer, which makes it more sensitive. Do not treat a long refresh lifetime as if it were harmless because the access token is short.

A design may use a sliding session lifetime, an absolute maximum lifetime, refresh-token rotation, or reauthentication after high-risk actions. These policies should be explicit and visible in the application behavior.

## 3. Example renewal timeline

Assume a fictional API issues an access token with a 10-minute lifetime. At minute 8, the client calls the authorization server to renew it using a refresh credential. The new access token receives a new expiry if renewal is authorized. This example illustrates the sequence, not a recommendation that all systems use 10 minutes.

The client should handle renewal failures safely. If the refresh credential is expired, revoked, or rejected, the client should clear the authenticated state and require sign-in. It should not loop indefinitely or keep retrying a stolen/rejected credential.

## 4. Clock skew and expiration boundaries

Issuer and resource-server clocks can differ. A verifier may allow a small tolerance, but the tolerance must be bounded and configured. A very large tolerance extends the usable window and can accidentally preserve a token long after its intended expiration.

Test boundary cases: a token just before expiration, exactly at expiration according to your library's rule, just after expiration, and a token with a future nbf. Do not rely on guesses about whether a particular library treats the exact boundary as inclusive; use its documentation and tests.

## 5. Renewal is not silent permission expansion

A refresh flow should not silently grant a broader scope than the original authorization. The authorization server determines whether the client and grant still qualify. If permissions or account state changed, the new access token should reflect the current policy. The client must treat refresh as a security-sensitive protocol operation.

For a first-party server-rendered application, renewing a server-side session may be simpler than exposing refresh tokens to a browser. For a mobile or public client, use the authorization provider's supported flow and safe credential storage.

## Practice exercise

For each change, state one likely benefit and one cost.

1. Reduce access-token lifetime.
2. Increase access-token lifetime.
3. Add a small clock-skew allowance.
4. Add automatic refresh without limiting refresh-token use.

### Answers

1. Benefit: shorter exposure after theft or permission change. Cost: more renewal traffic and possible interruptions.
2. Benefit: fewer renewal operations. Cost: longer exposure and more stale authorization data.
3. Benefit: fewer failures from minor clock differences. Cost: slightly widens the acceptance window.
4. Benefit: smoother user experience. Cost: a stolen refresh credential may be used repeatedly unless the system rotates, detects reuse, expires, and revokes it appropriately.

## Coding challenge: propose a renewal policy

A low-risk reading app wants users to remain signed in during a workday but must terminate access after account suspension. Propose a policy with at least two controls.

### Challenge answer

One possible approach is short-lived access tokens combined with a refresh flow that checks current account status and rotates refresh credentials. Account suspension should revoke or disable the grant/session so renewal fails promptly; if already-issued access tokens must stop immediately, add a revocation or introspection check rather than relying only on expiry. This is a design sketch—the exact policy should reflect the product's risk and identity provider capabilities.

## Key takeaways

- Lifetime balances exposure, freshness, renewal cost, and user experience.
- Access and refresh credentials have different purposes and protection needs.
- Clock-skew tolerance should be small, documented, and tested.
- Renewal must not silently bypass changed account status or broaden authorization.

## Further reading

- [RFC 7519, Sections 4.1.4–4.1.6: Time Claims](https://www.rfc-editor.org/rfc/rfc7519#section-4.1.4)
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
