# Chapter 026: Map Claims to Roles and Permissions

## Goals

Use validated claims as inputs to authorization without confusing a role label with a complete access decision.

## 1. Authentication context first

Only read permissions after the token has passed signature, issuer, audience, time, and token-profile validation. A decoded scope claim from an unverified token is attacker-controlled input. A validated claim is more trustworthy, but its meaning still depends on the issuer contract and your policy.

## 2. Roles, scopes, and permissions

A **role** groups capabilities, such as viewer or editor. A **scope** often describes delegated actions for a client, such as playlist:read. A **permission** may be a product-specific action or resource relationship. These terms vary between systems; document the semantics instead of relying on the label.

A broad role like admin can create unnecessary privilege. Prefer narrowly scoped actions and still check the requested resource. A playlist:read scope does not mean a user may read every playlist in every tenant.

## 3. Exact scope matching

OAuth scope values are generally represented as space-delimited strings. Parse complete scope tokens and compare exact values; do not use substring checks. For example, if the required scope is invoice:read, a naive substring test could incorrectly match invoice:read-all or xinvoice:read.

~~~js
function hasScope(scopeClaim, requiredScope) {
  if (typeof scopeClaim !== 'string') return false;
  const granted = new Set(scopeClaim.split(' ').filter(Boolean));
  return granted.has(requiredScope);
}

const allowed = hasScope('playlist:read playlist:share', 'playlist:read');
console.log(allowed); // true
~~~

This is an illustrative scope parser for a simple space-delimited claim. Follow the relevant protocol and issuer contract for normalization, duplicate values, and character rules.

## 4. Combine token permission with current resource policy

A safe decision often combines:

- A validated principal (who is making the request).
- A validated permission or scope (what the token permits broadly).
- The requested operation (what action is being attempted).
- Current resource context (owner, tenant, sharing, status, classification).

For example, allow reading playlist 19 only when the token has playlist:read and the current application policy says the subject owns playlist 19 or has an active share. This avoids treating the token as a complete database of permissions.

## 5. Stale permissions

If a user's role changes after token issuance, a self-contained JWT can continue to carry the older claim until expiry. Consider short token lifetimes, server-side permission checks, introspection, revocation, or another protocol-supported strategy based on the impact of stale access. High-risk operations may require a fresh authorization check or step-up authentication.

## Practice exercise

A token has a validated scope claim "document:read document:share". Decide whether it passes an exact scope check for:

1. document:read
2. document:delete
3. document:read-all

### Answers

1. Yes, the exact scope is present.
2. No, delete was not granted.
3. No, read-all is a different scope name; substring matching must not grant it.

## Coding challenge: authorize one document

A token has scope document:read and a validated subject account-31. A request asks for document-88, which belongs to a different tenant. Should the API return it? Explain the required checks.

### Challenge answer

No, unless a current sharing or cross-tenant policy explicitly grants access. The API should validate the token, require document:read, load document-88, and apply tenant/ownership/sharing policy using the validated subject and current state. The broad scope alone does not authorize reading every document.

## Key takeaways

- Never use claims before the token is validated.
- Roles, scopes, and permissions have distinct, application-defined semantics.
- Compare scopes as complete values, not substrings.
- Combine broad token grants with current object-level policy.
- Plan for stale claims when permissions can change before token expiry.

## Further reading

- [RFC 6749, Section 3.3: Access Token Scope](https://www.rfc-editor.org/rfc/rfc6749#section-3.3)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
