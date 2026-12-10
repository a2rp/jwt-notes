# 030. Mobile Apps, Native Storage, and Deep Links

## Learning goals

After this chapter, you can describe a mobile public client, protect tokens at rest, and avoid common mistakes with redirects and deep links.

## Mobile apps are public clients

A mobile app distributed to users cannot keep a shared client secret secret. An attacker can inspect the app package or instrument a device. Treat embedded API keys and OAuth client secrets as public identifiers, not proof of identity.

Use Authorization Code with PKCE for native OAuth sign-in. PKCE binds the authorization request to the token exchange using a verifier held by the app instance. Register exact redirect URIs and validate the authorization response state.

## Where to keep tokens

Keep a token in memory when possible. If it must survive app restarts, use platform-provided protected storage, such as iOS Keychain or Android Keystore-backed storage through a maintained library. Do not store credentials in ordinary preferences, a plain text file, logs, analytics, clipboard, or a committed configuration file.

Protected storage reduces extraction risk; it does not make a rooted or compromised device trustworthy. Use short lifetimes and least privilege.

## Deep links and redirects

An OAuth redirect returns control to the app. Prefer verified app links/universal links or a carefully registered private-use URI scheme. Validate state and the expected redirect. Do not place access tokens in URLs: URLs can leak through history, logs, screenshots, referrers, and other apps.

## Example flow

1. App creates a random PKCE verifier and its challenge.
2. App opens the system browser to the identity provider with client ID, redirect URI, state, and challenge.
3. Provider redirects back with an authorization code and state.
4. App checks state, then exchanges the code plus verifier.
5. App stores tokens in memory or protected platform storage and sends an access token only to the intended API over TLS.

## Exercises

1. Why can a mobile app not safely contain a client secret?
2. What does PKCE protect during authorization-code exchange?
3. Name two places where a token must not be stored or exposed.
4. Why should an app validate state after redirect?

### Answers

1. Users can inspect or instrument distributed app binaries, so a common embedded secret can be recovered.
2. It proves that the app instance exchanging the code holds the verifier associated with the initial authorization request.
3. Examples: logs, URLs, ordinary preferences, clipboard, analytics, or source control.
4. State helps bind the response to the app's initiated sign-in and mitigates request forgery or response mix-up.

## Challenge

Sketch a mobile sign-in flow that uses PKCE and stores a refresh credential safely. List the checks before calling an API.

### Sample answer

Use the system browser and Authorization Code with PKCE; validate state and the exact redirect; exchange the code with the verifier. Store refresh credentials in Keychain/Keystore-backed storage, keep access tokens short-lived, and send them only to the intended HTTPS API. Validate token issuer, audience, signature, time, and scopes on that API.

## Key takeaways

- A distributed native app is a public OAuth client.
- Use PKCE and exact redirect registration.
- Use operating-system protected storage and avoid token leakage through URLs or logs.
- Device storage protections do not eliminate the need for server-side verification.

## Further reading

- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252)
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
