# Chapter 010: Expiration and Time Claims: exp, nbf, and iat

## Goals

Understand JWT time claims, seconds-versus-milliseconds mistakes, clock skew, and why a token's lifetime affects risk.

## 1. NumericDate uses seconds

RFC 7519 defines NumericDate as seconds from 1970-01-01T00:00:00Z, ignoring leap seconds. The JWT claims exp, nbf, and iat use this representation. Many programming APIs return milliseconds, so converting carelessly can make a token expire far in the future or appear already expired.

A readable UTC time is useful for humans. A token carries the numeric value, commonly an integer such as 2000000000. Treat that number as an example unless it has been calculated for the intended time.

## 2. The three time claims

- **exp** (Expiration Time): after this time, the JWT must not be accepted. The recipient may allow only a small, explicitly configured clock-skew margin.
- **nbf** (Not Before): before this time, the JWT must not be accepted, except for an appropriate small skew allowance.
- **iat** (Issued At): records when the token was issued. It does not automatically force a maximum token age unless the application or profile checks it.

A simple acceptance idea is: current time is at or after nbf and before exp, with a small bounded clock tolerance. The precise rule should follow the relevant protocol and library behavior.

## 3. NumericDate example

Suppose a test token is created at 12:00 UTC and is intended to expire at 12:15 UTC. Its exp is the Unix-seconds value corresponding to 12:15 UTC. The issuer and verifier must use the same units. Do not put a JavaScript-style millisecond timestamp directly into exp without converting it to seconds.

Conceptual JavaScript conversion:

~~~js
const numericDateSeconds = Math.floor(Date.now() / 1000);
~~~

This line illustrates the unit conversion only. Use a JWT library's supported setters and validation rather than hand-building or verifying token strings.

## 4. Expiration does not solve everything

Shorter lifetimes reduce the time a stolen token may remain useful, but can increase refresh traffic and operational complexity. Longer lifetimes may improve convenience but make stolen credentials usable for longer and claims stale for longer. No single duration fits every system; choose it from risk, protocol, and operational requirements.

A valid exp does not revoke a token when an account is disabled or permissions change. Options include short-lived access tokens, a revocation mechanism, key rotation after compromise, or server-side state. Each choice has costs.

## 5. Clock skew

Issuer and verifier clocks may differ slightly. A small tolerance can reduce failures caused by clock drift, but a large tolerance silently extends or advances the validity window. Synchronize clocks with trusted time services, monitor drift, and choose a narrow documented tolerance. Do not set an arbitrary huge leeway to hide an incorrect clock.

## 6. Validate presence and type

A profile may require exp even though the base JWT format does not require every claim. The verifier should reject a token missing a required expiry and reject an exp with the wrong JSON type. Also validate not-before and maximum-age rules if the profile requires them. Use a maintained library that performs standard checks, then add the application's additional policy checks.

## Practice exercise

A token has iat = 1,900,000,000 and exp = 1,900,000,600. Assume these are NumericDate seconds.

1. What is the intended lifetime between them?
2. If a program supplies a millisecond timestamp as exp, what kind of bug may result?
3. Does iat alone make the token expire after ten minutes?
4. If the API's profile requires exp but it is absent, should the API accept the token?

### Answers

1. 600 seconds, or 10 minutes.
2. The numeric value may be about one thousand times too large, causing the token to appear valid far too long.
3. No. The application must enforce a maximum age or use an exp claim.
4. No. A required claim missing from the application's token profile is a validation failure.

## Coding challenge: set a bounded lifetime

An access token is issued at 09:30:00 UTC and the service's documented maximum lifetime for this example is 15 minutes. State the intended exp time and two checks the API should make.

### Challenge answer

The intended expiration is 09:45:00 UTC. The issuer should encode the corresponding NumericDate in seconds, and the API should validate that the signature and trusted issuer are correct, then validate the expected audience and exp under a small configured clock-skew policy. It should also enforce any required token type and authorization rules. The 15-minute interval is only this exercise's policy, not a universal recommendation.

## Key takeaways

- exp, nbf, and iat are NumericDate values in seconds.
- iat records issuance; it does not automatically impose a maximum age.
- Require exp when your application profile needs it, and check type and validity.
- Use a small documented clock-skew margin and synchronize system clocks.
- Token lifetime is one part of a broader revocation and risk strategy.

## Further reading

- [RFC 7519, Section 2: NumericDate](https://www.rfc-editor.org/rfc/rfc7519#section-2)
- [RFC 7519, Section 4.1.4: exp](https://www.rfc-editor.org/rfc/rfc7519#section-4.1.4)
- [RFC 7519, Section 4.1.5: nbf](https://www.rfc-editor.org/rfc/rfc7519#section-4.1.5)
- [RFC 7519, Section 4.1.6: iat](https://www.rfc-editor.org/rfc/rfc7519#section-4.1.6)
