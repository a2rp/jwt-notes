# 034. JWT Across Services and API Gateways

## Learning goals

Understand where JWT validation can happen in a multi-service system, how audiences constrain tokens, and why forwarded identity needs a trust boundary.

## Common architectures

1. **Each service validates the token.** Every service independently verifies signature, issuer, audience, and time. This gives each service a clear trust decision but requires shared configuration and key discovery.
2. **Gateway validates at the edge.** The gateway checks the external token and forwards a trusted identity context over a protected internal connection. Internal services must accept that context only from the gateway.
3. **Token exchange.** A gateway or service obtains a narrower token for the next service, with that service as the audience.

A gateway can reduce duplicated external checks, but it must not become a path for spoofed identity headers. Strip user-supplied identity headers before setting trusted ones. Protect internal links with TLS and service authentication.

## Audience and least privilege

A token for billing should not automatically work at search. Use distinct audiences or another explicit service-authorization policy. Prefer short-lived tokens with only the needed scopes. A JWT can be valid cryptographically yet wrong for the receiving service.

Do not forward an end user's token everywhere without a reason. Consider token exchange or a backend service credential when one service calls another.

## Example trust flow

- Public client sends a token with aud=https://api.example.test.
- Gateway validates it against the configured issuer and API audience.
- Gateway removes any inbound X-User-Id header.
- Gateway forwards a signed or otherwise authenticated internal context to services.
- Billing service checks the internal caller and its own route policy.

## Exercises

1. What risk appears if a service trusts identity headers from any client?
2. Why might separate audiences help?
3. Does gateway validation remove the need to secure gateway-to-service traffic?
4. Why not forward every user token to every internal service?

### Answers

1. An attacker can forge a header such as X-User-Id and impersonate another principal.
2. They limit token reuse to intended recipients and clarify trust boundaries.
3. No. Internal traffic and identity propagation still require integrity, authentication, and access control.
4. It unnecessarily expands token exposure and privilege; downstream services may need a different audience or narrower credential.

## Challenge

Design a gateway-to-orders-service identity flow. Include how to prevent client-supplied identity headers from being trusted.

### Sample answer

Gateway validates an access token intended for the public API, strips inbound identity headers, and sends a gateway-authenticated request over TLS. Orders service accepts the identity context only from the authenticated gateway and applies its own authorization policy. If independent downstream authorization is needed, use a narrowly scoped token whose audience is the orders service.

## Key takeaways

- Every service boundary needs an explicit trust decision.
- Audience and scope should match the intended service and action.
- Never trust caller-supplied identity headers.
- Secure internal hops and minimize forwarded credentials.

## Further reading

- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP Microservices Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Microservices_Security_Cheat_Sheet.html)
