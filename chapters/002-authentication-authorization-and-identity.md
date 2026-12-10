# Chapter 002: Authentication, Authorization, and Identity

## Goals

Learn to distinguish identity, authentication, and authorization. These ideas are related, but mixing them up leads to insecure API decisions.

## 1. Identity: who is being represented?

An identity is a representation of an entity in a system: a person, service, device, or process. In a login application, an account might have a stable internal identifier such as user-482. A display name or email can change; the internal subject identifier should be selected according to the application's identity model.

JWTs commonly carry a subject claim called sub. It identifies the principal the token is about. The exact interpretation belongs to the application. A sub value such as "482" does not prove that the subject exists or that the token is trusted; it is simply data until token validation succeeds.

## 2. Authentication: did the claimant prove control?

Authentication is the process of checking evidence for an identity. A password is one kind of evidence. Other methods include a passkey, a hardware security key, a one-time code, or a service credential. Multi-factor authentication combines different categories of evidence, such as something you know and something you possess.

A JWT usually appears after some authentication step. It is not necessarily the authentication process itself. The issuing system decides whether the evidence was good enough, then may issue a credential for later requests.

## 3. Authorization: what may the principal do?

Authorization is the decision to allow or deny an action on a resource. Examples:

- Can user-482 read playlist 19?
- Can this service publish an event to the billing queue?
- Can this administrator change account settings?

A token can carry a role or scope that helps a service make a decision, but the application must define the meaning and freshness of that data. A token that has a verified role claim of "editor" still does not automatically permit every edit. The server must check the requested action, target object, tenant boundary, and current policy.

## 4. Follow the two-step mental model

For a protected request, reason in this order:

1. **Authenticate the credential:** Is it a supported token, correctly signed, issued by a trusted authority, intended for this API, unexpired, and otherwise valid under the application profile?
2. **Authorize the action:** Given the validated principal and current policy, may it perform this specific operation on this specific object?

Passing step 1 does not guarantee step 2. Authentication is not a universal permission grant.

## 5. Example: a playlist API

Suppose a token has these claims after validation:

~~~json
{
  "sub": "user-482",
  "aud": "playlist-api",
  "scope": "playlist:read"
}
~~~

The API can now associate the request with subject user-482 and see that the token was intended for playlist-api. If the request asks to read playlist 19, the service must still check whether that playlist belongs to the user, is shared with them, or is available under another policy. A broad scope is not a substitute for object-level access checks.

If the token is instead intended for a photo API, the playlist API should reject it even when the signature is valid. That is an authentication/validation failure for this API, not an authorization decision about playlist 19.

## 6. Roles, scopes, and attributes

A **role** groups permissions, for example viewer, editor, or administrator. A **scope** often names a bounded action granted to a client, such as invoice:read. An **attribute-based** rule may use facts such as account ownership, organization, time, or data classification.

These are design patterns, not interchangeable magic words. Keep privileges narrow, use the server's policy as the authority, and avoid putting sensitive details into claims. If permission changes must take effect immediately, a long-lived self-contained token can be a poor source of the only authorization state.

## Practice exercise

Label each item as identity, authentication, or authorization.

1. The account identifier user-482.
2. Checking a passkey during sign-in.
3. Deciding whether the user may delete document 12.
4. Checking whether a token's audience equals api.example.test.
5. Mapping a validated subject to the account's current membership.

### Answers

1. **Identity representation.** It identifies the subject within the application's model.
2. **Authentication.** The system checks evidence of control.
3. **Authorization.** It is a permission decision about an action and resource.
4. **Token validation / authentication of the request credential.** Audience validation checks whether this token was meant for this recipient.
5. **Authorization context lookup.** It retrieves policy-relevant facts after establishing the validated principal.

## Coding challenge: find the missing check

A handler verifies the JWT signature, reads sub, and returns any invoice whose number appears in the URL. What important decision is missing?

### Challenge answer

The handler has not shown an authorization check connecting the validated subject to that invoice. It must establish whether that principal may read that particular invoice, including tenant or ownership rules. It should also validate the token's issuer, audience, time claims, and expected token profile; signature verification alone is insufficient.

## Key takeaways

- Identity names a principal; authentication checks evidence; authorization decides access.
- JWT claims can supply validated context, but they do not define the application's entire access policy.
- Check permissions for the particular action and resource, not only for a broad role.
- Reject credentials intended for a different recipient before making access decisions.

## Further reading

- [RFC 7519: JWT claims](https://www.rfc-editor.org/rfc/rfc7519#section-4)
- [RFC 8725: Validate issuer and subject](https://www.rfc-editor.org/rfc/rfc8725#section-3.8)
