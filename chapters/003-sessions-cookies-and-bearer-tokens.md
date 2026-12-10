# Chapter 003: Sessions, Cookies, and Bearer Tokens

## Goals

Compare a server-side session with a bearer-token design, and understand how cookies and Authorization headers transport credentials.

## 1. What is a session?

In a server-side session design, the server keeps session state, such as the authenticated account and session expiry. The browser stores an opaque session identifier, often in a cookie. On each request the server looks up that identifier and retrieves the session state.

A session ID should be unpredictable, protected in transit, and treated as a credential. If an attacker steals it, the attacker may be able to act as the user until the session is revoked or expires. A session is not automatically secure just because its data lives on the server.

## 2. What is a bearer token?

A bearer credential grants access to whoever possesses it. An OAuth access token is often sent as a bearer token in the HTTP Authorization header:

~~~http
GET /v1/playlists HTTP/1.1
Host: api.example.test
Authorization: Bearer eyJ...example-token...
~~~

The shortened value above is illustrative only. Do not send a made-up token or copy this sample into an application. The word “bearer” is important: possession is usually enough to present the credential, so protect it like a password.

A JWT is one possible token format. Not every bearer token is a JWT, and not every JWT is an OAuth access token.

## 3. Cookie transport and header transport

Browsers automatically attach matching cookies to requests. This can be convenient for a first-party website, but automatic attachment means cross-site request forgery (CSRF) must be considered. Cookie settings such as Secure, HttpOnly, and an appropriate SameSite policy can help reduce risk; they do not replace all application defenses.

A token explicitly attached by application code in an Authorization header is not normally attached automatically by the browser to a cross-site form. That changes the CSRF threat, but it does not make browser storage safe from cross-site scripting (XSS). Malicious script running in the application origin may be able to read a token stored in JavaScript-accessible storage or use it while it is available.

The choice depends on the client, threat model, identity provider, and architecture. Do not assume that localStorage, cookies, or JWTs are universally best.

## 4. Compare common designs

| Design | State location | Typical transport | Strengths | Trade-offs |
|---|---|---|---|---|
| Server-side session | Server or session store | Cookie with opaque ID | Straightforward revocation and centralized state | Requires lookup and shared session infrastructure across servers |
| Opaque access token | Authorization server or introspection service | Authorization header | Token contents need not expose claims; central control | Resource server may need introspection or cached state |
| Signed JWT access token | Token carries claims; verifier has key | Authorization header or another deliberate channel | Local verification can reduce per-request lookup | Revocation, claim freshness, key rotation, and token size need careful design |

These are options, not a ranking. A short-lived signed JWT may suit a distributed API. A session may suit a conventional web app. A hybrid system may use both.

## 5. Request flow examples

Cookie-based browser request:

~~~http
GET /account HTTP/1.1
Host: app.example.test
Cookie: __Host-session=opaque-random-value
~~~

Bearer-token API request:

~~~http
GET /v1/account HTTP/1.1
Host: api.example.test
Authorization: Bearer TOKEN_VALUE
~~~

Both examples carry credentials and therefore require TLS. Avoid placing credentials in query strings: URLs often appear in logs, browser history, analytics, and referrer data.

## 6. A simple decision checklist

Ask:

- Is the client a browser, mobile application, service, or command-line tool?
- Do permissions need to change immediately?
- Can the system safely store and rotate keys or sessions?
- How will stolen credentials be detected and revoked?
- What CSRF and XSS defenses fit this client?
- Does each API need to validate the credential locally, or should it consult a central service?

If a JWT does not solve a concrete need, choose a simpler credential model.

## Practice exercise

Choose session cookie, bearer token, or “depends,” and explain one concern.

1. A browser automatically sends an opaque session ID to its own website.
2. A mobile app calls an API using a token in an Authorization header.
3. A team says JWT must be used because it is newer.
4. A high-risk admin session must be revoked immediately after an incident.

### Answers

1. **Session cookie.** Protect it with TLS and appropriate cookie settings, and consider CSRF.
2. **Bearer token.** Protect storage and transport; client compromise can still steal or misuse it.
3. **Neither choice follows from that claim.** Select a design from requirements and threat model, not novelty.
4. **Often a server-controlled session or revocation-aware design.** A self-contained token that remains accepted until expiry may not satisfy immediate revocation needs.

## Coding challenge: choose for two clients

A service has a browser-based staff portal and a native mobile client. Give one plausible credential approach for each and name a security question you would test.

### Challenge answer

A plausible design is an HttpOnly, Secure, appropriately SameSite session cookie for the first-party portal, plus an OAuth-style access token sent in the Authorization header by the native app. This is only a starting point. Test the portal's CSRF protections and session revocation; test the mobile client's secure credential storage, refresh behavior, and response to device loss. An identity provider's architecture may lead to another sound design.

## Key takeaways

- A session is server-side state; a session cookie often carries an opaque lookup key.
- A bearer token is usable by its possessor; treat it as a secret credential.
- JWT is one token format, not a synonym for access token or bearer token.
- Cookie and header transports have different CSRF and XSS considerations.
- Select the simplest design that meets the product's security and operational needs.

## Further reading

- [RFC 6750: OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
