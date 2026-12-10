# 031. TLS, CORS, Cookies, and Secure Transport

## Learning goals

Learn how HTTPS, CORS, and cookies affect JWT requests, and distinguish transport protection from token validation.

## TLS protects the connection

Bearer tokens grant access to whoever possesses them. Send them only over HTTPS. TLS protects data in transit from network observers and helps authenticate the server endpoint. It does not make an incorrectly issued or over-privileged token safe, and it does not replace signature and claim validation.

Never disable certificate verification to “fix” a development error. Install a trusted development certificate or use a local test setup deliberately.

## CORS is a browser policy

Cross-Origin Resource Sharing (CORS) tells browsers which origins may make certain cross-origin requests and read responses. It is not authentication. A server still validates every credential and authorization decision. Avoid broad credentialed CORS rules, especially wildcard origins.

For a browser API, allow only the origins and headers the app needs, such as Authorization and Content-Type. Handle preflight OPTIONS requests without treating them as authenticated business actions.

## Cookies and Authorization headers

A JavaScript client often explicitly sends a bearer token in the Authorization header. A cookie-authenticated browser request sends matching cookies automatically, which creates CSRF considerations. Choose one model intentionally and configure CORS and CSRF defenses to match it.

Example request:

~~~http
GET /api/profile HTTP/1.1
Host: api.example.test
Authorization: Bearer eyJ...example
~~~

Do not put tokens in query strings. URLs commonly reach logs, browser history, analytics, and referrer data.

## Exercises

1. What does TLS provide, and what does it not provide?
2. Is CORS an authentication mechanism?
3. Why does cookie authentication need CSRF analysis?
4. Where should a bearer token go in a typical API request?

### Answers

1. TLS protects the connection in transit and authenticates the server endpoint; it does not validate JWT claims or decide permissions.
2. No. CORS is a browser cross-origin policy. The API must authenticate and authorize requests itself.
3. Browsers attach matching cookies automatically, so a cross-site action may carry the user's cookie.
4. In the Authorization header over HTTPS, not in the URL.

## Challenge

A frontend at app.example.test calls api.example.test using an Authorization header. Name the transport, CORS, and API checks you need.

### Sample answer

Use valid HTTPS for both origins. Configure the API to allow the exact frontend origin and required headers/methods. The API verifies the expected signature algorithm, trusted key, issuer, audience, expiration, and route-specific permission. CORS does not replace these checks.

## Key takeaways

- Use TLS for bearer credentials.
- CORS is not authentication or complete CSRF defense.
- Cookies and explicit bearer headers have different browser threat models.
- Keep credentials out of URLs.

## Further reading

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [OWASP Cross Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
