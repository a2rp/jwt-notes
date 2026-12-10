# 029. Browser Storage, XSS, and CSRF

## Learning goals

By the end of this chapter, you can explain where a browser may keep a token, why JavaScript-readable storage raises XSS risk, how cookies change the threat model, and what CSRF defenses do.

## Three places you may encounter

- **JavaScript memory:** a variable in the running page. A page reload usually clears it. Any script running in the page can read it.
- **Web Storage:** localStorage and sessionStorage are convenient but readable by JavaScript on the same origin. An XSS bug can therefore expose stored bearer tokens.
- **Cookies:** the HttpOnly attribute prevents JavaScript from reading the cookie. Secure limits it to HTTPS, and SameSite affects cross-site sending. Cookies are sent automatically in matching requests, which creates CSRF considerations.

No storage choice makes a compromised browser safe. The goal is to reduce token exposure, limit token lifetime and authority, and defend the browser request flow.

## A practical decision

For a browser app, avoid putting long-lived credentials in JavaScript-readable storage. A common architecture keeps refresh credentials in a Secure, HttpOnly, appropriately SameSite cookie and uses a short-lived access token in memory. Another option is a Backend-for-Frontend (BFF): browser code talks to your server, and the server holds OAuth tokens.

The right design depends on your application, cross-site deployment, identity provider, and threat model. SameSite is useful but does not replace CSRF defenses in every cookie-based design.

## Cookie example

An HTTP response might set a session/refresh cookie like this:

~~~http
Set-Cookie: refresh=opaque-random-value; Path=/auth/refresh; HttpOnly; Secure; SameSite=Lax
~~~

Do not put secrets in a cookie merely because it is HttpOnly. Validate requests, use HTTPS, and scope cookies narrowly. A JWT in a cookie is still a bearer credential and needs expiration, verification, and revocation planning.

## CSRF basics

Cross-Site Request Forgery (CSRF) abuses the browser's automatic credential sending. If an authenticated cookie is attached to a request initiated by another site, the target server might mistake the request for the user's deliberate action.

Possible defenses include:

1. SameSite cookie settings selected for the app's cross-site needs.
2. Anti-CSRF tokens bound to the user's session, checked on state-changing requests.
3. Origin/Referer validation where appropriate.
4. Avoiding state changes through GET.
5. A BFF design that validates requests and keeps provider tokens server-side.

CORS is not a general CSRF defense: it controls whether browser JavaScript can read certain responses; it does not by itself prevent every cross-site request from being sent.

## XSS basics

Cross-Site Scripting (XSS) runs attacker-controlled script in your origin. Such a script can make requests as the user and can read any token exposed to JavaScript. HttpOnly blocks direct cookie reads, but does not stop injected code from issuing authenticated requests through the browser.

Reduce XSS risk with context-aware output encoding, safe DOM APIs, careful sanitization of user-authored HTML, dependency hygiene, and a Content Security Policy (CSP) as a defense-in-depth measure.

## Exercises

1. Why is localStorage risky for a long-lived refresh token?
2. What do HttpOnly, Secure, and SameSite each contribute?
3. Why does HttpOnly not fully protect a user from XSS?
4. Why is CORS alone not a complete CSRF defense?

### Answers

1. Any script executing in the same origin can read it; XSS can exfiltrate the long-lived credential.
2. HttpOnly blocks JavaScript reads, Secure restricts transmission to HTTPS, and SameSite limits some cross-site cookie sending.
3. Injected script can still perform authenticated actions using the browser even if it cannot extract the cookie value.
4. CORS primarily governs browser access to responses. Some cross-site requests can still be sent, and cookie credentials may be attached depending on request and cookie settings.

## Challenge

Design a browser app flow that keeps a provider refresh token out of JavaScript. Name one CSRF defense and one XSS defense.

### Sample answer

Use a BFF. Store the provider refresh token only on the server; issue a narrowly scoped Secure, HttpOnly, SameSite session cookie to the browser. Validate state-changing requests with an anti-CSRF token and origin checks. Encode output and use safe DOM APIs to reduce XSS risk.

## Key takeaways

- Browser-readable storage is exposed to scripts running on that origin.
- HttpOnly reduces cookie theft but cannot prevent script-driven actions.
- Cookie authentication requires deliberate CSRF protection.
- CORS, CSP, and cookie attributes solve different parts of the problem.

## Further reading

- [OWASP HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html)
- [OWASP Cross Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
