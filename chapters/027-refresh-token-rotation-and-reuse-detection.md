# Chapter 027: Refresh Token Rotation and Reuse Detection

## Goals

Explain refresh-token rotation, understand what reuse detection can reveal, and plan for concurrency and secure storage.

## 1. What a refresh token can do

A refresh token is presented to the authorization server to obtain new access tokens. It is not an ordinary API credential. Because it can renew access, protect it more carefully than a short-lived access token. Follow the authorization server's supported flow and storage guidance.

## 2. Rotation sequence

With refresh-token rotation, a successful refresh replaces the old token with a new one:

1. Client sends refresh token RT-1 to the authorization server.
2. The server validates the client/grant and atomically marks RT-1 as consumed.
3. The server returns a new access token and replacement refresh token RT-2.
4. The client stores RT-2 and discards RT-1.

If RT-1 is later presented again, the server may treat that as evidence that a copied token was replayed. A policy can revoke the token family or session and require sign-in again. This improves detection but can sign out a legitimate client if it races or fails to store the new token.

## 3. Make rotation atomic

Two simultaneous requests may try to use the same refresh token. If the server processes both independently, it may issue two successors or incorrectly flag a normal retry as theft. The authorization server needs an atomic state transition, an appropriate idempotency/retry policy, or another provider-defined mechanism.

The client should serialize refresh operations where practical. It should not retry a consumed token forever. If a response is lost after the server rotates a token, recovery behavior depends on the provider design; do not invent a permissive exception that defeats reuse detection.

## 4. Reuse detection and token families

A server can associate rotated tokens with a grant or family. If an already-consumed ancestor is replayed, it can revoke the family so both attacker and legitimate client must reauthenticate. Keep only the state needed to enforce this policy and protect it as security data.

Rotation is not an excuse for long-lived, unprotected tokens. Use secure transport, protect client storage, set expiry and revocation behavior, and consider sender-constrained tokens where the protocol and client support them.

## 5. Storage and logging

Never log refresh tokens. Do not put them in URLs, analytics, browser history, or source control. A backend confidential client may store them in a protected server-side secret/session store. A mobile app should use platform-provided secure storage according to its threat model. Browser apps should follow the current OAuth browser-app guidance and provider recommendations; JavaScript-accessible storage has XSS exposure.

## Practice exercise

1. What happens to RT-1 after a successful rotation?
2. Why might replaying RT-1 indicate theft?
3. What normal client behavior can look like reuse if the system is poorly designed?
4. Should a refresh token be sent to a resource API such as playlist-api?

### Answers

1. It is consumed/invalidated and replaced by RT-2 under the rotation policy.
2. A party may have copied RT-1 and is attempting to use it after the legitimate client already exchanged it.
3. Two concurrent refreshes, a lost response, or an uncontrolled retry may present an already-consumed token.
4. No. It should be sent to the authorization server's token endpoint according to the configured flow.

## Coding challenge: model the state change

Write the safe conceptual database transition when RT-1 is used successfully, then describe what to do if RT-1 is presented again later.

### Challenge answer

Atomically verify that RT-1 is active, mark it consumed, create RT-2 linked to the same grant/family, and return RT-2 only after the state change succeeds. On a later replay of RT-1, apply the provider's reuse-detection policy—commonly revoke the related family/grant and require fresh authentication—while recording a redacted security event. Handle legitimate retry/race behavior explicitly without making replay silently acceptable.

## Key takeaways

- Refresh tokens renew access and deserve strong protection.
- Rotation replaces a token after successful use and can expose replay.
- Atomic server state and client-side request coordination matter.
- A reused token may require revoking the token family and reauthentication.
- Never log refresh tokens or send them to resource APIs.

## Further reading

- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
- [OAuth 2.0 Security Best Current Practice, Section 4.14: Refresh Tokens](https://www.rfc-editor.org/rfc/rfc9700#section-4.14)
- [RFC 6749, Section 6: Refreshing an Access Token](https://www.rfc-editor.org/rfc/rfc6749#section-6)
