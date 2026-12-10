# Chapter 006: Claims: Registered, Public, and Private

## Goals

Identify the main categories of JWT claims and choose claim names and values that different systems can interpret safely.

## 1. What is a claim?

A claim is a statement about a subject or about the token itself. A claims set is a JSON object. For example:

~~~json
{
  "iss": "https://identity.example.test",
  "sub": "account-204",
  "aud": "orders-api",
  "https://shop.example.test/claims/plan": "standard"
}
~~~

The trusted interpretation comes from the issuer's contract and the receiver's validation rules—not from the spelling of the claim. Before accepting any claim, first validate the token according to the API's profile.

## 2. Registered claim names

RFC 7519 defines a set of registered claim names, including iss (issuer), sub (subject), aud (audience), exp (expiration time), nbf (not before), iat (issued at), and jti (JWT ID). These names have standardized meanings, though many are optional in the base JWT specification. A particular application profile can require them.

A registered name does not mean the claim is automatically present or valid. For example, an API that requires an aud claim must reject a token when the value is absent or does not identify that API.

## 3. Public claim names

Public claim names are intended for interoperable use. RFC 7519 describes registration through the IANA JSON Web Token Claims registry, or using collision-resistant names such as a URI controlled by the claim creator. A URL-shaped claim name is an identifier; it does not instruct the verifier to fetch that address.

Example:

~~~json
{
  "https://shop.example.test/claims/plan": "standard"
}
~~~

The receiving application must know what the name means, which values are allowed, and which issuer is allowed to assert it.

## 4. Private claim names

Private claim names are agreed between a particular issuer and consumer. For a tightly controlled internal system, they might use short names such as tenant or permissions. If two parties independently use the same name to mean different things, confusion can result. Use names that are unique within the application contract, document their types, and reject unexpected values.

A claim name being private does not make its value secret. A signed JWT payload is ordinarily readable. Never add a password, private key, payment card number, or unnecessary personal data merely because a claim name looks obscure.

## 5. Define a claim contract

For every custom claim, document:

- The exact claim name and JSON type.
- Which trusted issuer may set it.
- Which audiences may receive it.
- Whether it is required or optional.
- The allowed values and how to handle unknown values.
- Whether the value can become stale before the token expires.
- Whether the value is appropriate to expose to the token holder.

For example, a permission list may be a string array:

~~~json
{
  "permissions": ["invoice:read", "invoice:download"]
}
~~~

The API should not treat a free-form string as a verified permission just because it appears under the expected name. It should require a trusted issuer, token profile, and correct type, then apply current resource-level rules.

## 6. Duplicate and conflicting meanings

Avoid assigning one claim name multiple incompatible meanings. Two services may otherwise disagree about whether a value means a user ID, a client ID, or an organization ID. Avoid duplicate JSON member names; parser behavior may differ. If multiple token kinds share an issuer, give them mutually exclusive validation rules, such as distinct audiences, token types, or keys.

## Practice exercise

Classify each claim name as registered, custom public-style, or private/application-specific.

1. iss
2. https://shop.example.test/claims/plan
3. tenant
4. aud

Then decide whether a claim called internal-secret is confidential just because of its name.

### Answers

1. Registered.
2. A collision-resistant, public-style custom name.
3. Private/application-specific unless the application has registered or otherwise standardized its meaning.
4. No. Claim names do not hide values. A signed JWT payload can be decoded by its holder.

## Coding challenge: write a claim contract

Design a claim for a tenant identifier. Specify a name, type, issuer requirement, and one validation rule.

### Challenge answer

One reasonable private claim is tenant_id with a string value such as "tenant-73". The application could require tokens issued by its own identity service, meant for the orders-api audience, and require tenant_id to match the tenant that owns the requested order. A collision-resistant claim name can be preferable when several independently developed parties exchange tokens. This is a design example, not a universal standard.

## Key takeaways

- Registered names have standard meanings, but their presence and validity still need checking.
- Public and private claim names both require a documented contract.
- Custom names should avoid collisions and values should have explicit types.
- A claim name never turns readable data into a secret.

## Further reading

- [RFC 7519, Section 4: JWT Claims](https://www.rfc-editor.org/rfc/rfc7519#section-4)
- [IANA JSON Web Token Claims registry](https://www.iana.org/assignments/jwt/jwt.xhtml#claims)
- [RFC 8725, Section 3.12: Mutually exclusive validation rules](https://www.rfc-editor.org/rfc/rfc8725#section-3.12)
