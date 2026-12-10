# Chapter 023: Validate Issuer, Audience, Subject, and Time

## Goals

Turn common registered claims into a concrete validation profile and avoid treating them as passive metadata.

## 1. Validate a profile, not a pile of strings

Each API should define which issuer it trusts, how the issuer's verification key is obtained, which audience identifies this API, which token type it accepts, and which claims are required. A claim matching a string in isolation is not enough. The token's cryptographic key must be bound to the expected issuer, and the token must follow the expected profile.

For example, an orders API profile might require:

- Issuer exactly equal to https://login.example.test.
- Audience containing orders-api.
- A supported signature algorithm and key from that issuer.
- An unexpired exp and a valid nbf when present or required.
- A non-empty subject that resolves to an allowed account or service.
- A required access-token type and a narrow permission claim for the route.

This is a teaching example. Your identity provider's protocol profile may add or change requirements.

## 2. Issuer and key binding

The iss claim says who the issuer is. The API must validate the claim and verify using a key that is trusted for that issuer. Never accept a token signed by an arbitrary key just because its iss text matches the expected value. If multiple issuers exist, map each configured issuer to its own trusted metadata and key source.

## 3. Audience and recipient separation

A token issued for one API should not be accepted by another API by default. The aud value can be a string or an array. The verifier should ensure the expected audience is present according to the profile. Do not accept partial or fuzzy string matching such as “the audience starts with orders.” Use exact identifiers.

If a token has multiple audiences, each recipient must follow the protocol and validate that it is an intended audience. Keep token profiles mutually exclusive so an ID token or password-reset token cannot be substituted for an access token.

## 4. Subject and authorization context

After token validation, interpret sub within the issuer's namespace. Map it to a current application account or service identity when appropriate. Check account disabled state, tenant membership, and access to the target object as required. A valid subject does not imply administrator privileges or ownership of every resource.

## 5. Time validation

Require exp when your application profile depends on expiry. Validate NumericDate type and expiration, apply only a small documented clock tolerance, and validate nbf if present or required. If the application needs a maximum age, enforce it explicitly using iat; the mere presence of iat does not limit token age.

## 6. Fail closed and test boundaries

Reject missing, malformed, or conflicting required claims. Do not convert a numeric string to a number silently if the profile requires a JSON number. Add tests for wrong issuer, wrong audience, expired token, future nbf, missing exp, unsupported algorithm, unknown kid, and a valid signature from an untrusted issuer.

## Practice exercise

An API expects issuer A and audience media-api. Consider each token:

1. Correct issuer, correct audience, wrong signing key.
2. Correct trusted key, issuer A, audience reports-api.
3. Correct signature and issuer, audience media-api, expired exp.
4. Valid token for media-api, subject account-9, but account-9 is disabled.

Which checks should reject them?

### Answers

1. Reject: the key is not trusted for issuer A or the signature does not validate with that issuer's configured key.
2. Reject: audience mismatch.
3. Reject: expiration validation fails.
4. Authentication may succeed, but the application should deny the request based on current account status. This is a policy/authorization check after token validation.

## Coding challenge: write a verification checklist

Write a seven-step list an API should apply before granting a request based on a JWT.

### Challenge answer

A reasonable checklist is: (1) parse within size and format limits; (2) select a key only from the configured trusted issuer; (3) enforce an explicit algorithm allow-list and matching key type; (4) verify the signature; (5) validate exact issuer and intended audience; (6) validate required token type, time claims, and required claim types; (7) resolve the subject and authorize the requested action against current resource policy. Fail closed at every step.

## Key takeaways

- Validate a complete application profile, not only a signature or one claim.
- Bind trusted keys to configured issuers and compare audiences exactly.
- Validate time claims with correct units, types, and a small clock tolerance.
- A valid subject still requires current authorization and resource checks.
- Distinguish token kinds with mutually exclusive validation rules.

## Further reading

- [RFC 8725, Section 3.8: Validate Issuer and Subject](https://www.rfc-editor.org/rfc/rfc8725#section-3.8)
- [RFC 8725, Section 3.9: Validate Audience](https://www.rfc-editor.org/rfc/rfc8725#section-3.9)
- [RFC 8725, Section 3.12: Mutually Exclusive Validation Rules](https://www.rfc-editor.org/rfc/rfc8725#section-3.12)
- [RFC 7519, Section 4.1: Registered Claims](https://www.rfc-editor.org/rfc/rfc7519#section-4.1)
