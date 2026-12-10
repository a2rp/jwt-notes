# Chapter 024: Bearer Authorization Headers and HTTP Flow

## Goals

Send bearer access tokens in the standard HTTP header, protect them in transit, and distinguish authentication failure from insufficient permission.

## 1. The Authorization header

OAuth bearer-token usage defines the Authorization request header form:

~~~http
GET /v1/playlists HTTP/1.1
Host: api.example.test
Authorization: Bearer ACCESS_TOKEN_VALUE
~~~

The placeholder is not a real credential. A client should obtain a token from its identity provider and send it only to the intended API over HTTPS. TLS protects the network connection; token validation protects the API's decision boundary.

## 2. Do not put bearer tokens in URLs

Avoid query strings such as /playlists?access_token=... URLs can be copied, stored in browser history, included in logs, analytics, monitoring, and referrer information. Use the Authorization header when the protocol supports it. Do not print complete Authorization headers in application logs or error reports.

## 3. A request-processing sequence

A resource server can process a request in this order:

1. Apply request-size and basic syntax limits.
2. Extract one credential from the documented location.
3. Validate the token's structure, algorithm, key, issuer, audience, time, and profile.
4. Build a trusted principal from validated claims.
5. Check permission for the requested action and resource.
6. Return the resource or an appropriate error.

Reject duplicate or ambiguous credential inputs according to a documented rule. Do not try several locations and silently select whichever looks valid.

## 4. 401 and 403 are different

A **401 Unauthorized** response means the request lacks valid authentication credentials, despite the historical name. A server may include a WWW-Authenticate challenge. A **403 Forbidden** response generally means the request was understood but the authenticated principal is not allowed to perform that action.

A simplified response for an invalid bearer token can use:

~~~http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token"
~~~

A valid token missing required scope may result in 403 and an insufficient-scope challenge, according to the service's protocol. Avoid returning detailed cryptographic diagnostics to public callers; keep safe diagnostics in protected logs.

## 5. Client behavior

A client should send the token only to the expected origin and API. It should not forward credentials automatically to a redirect destination with a different origin. When a token expires, follow the authorization server's renewal flow; do not repeatedly retry the same invalid token forever.

The Authorization header is a transport choice, not proof of validity. The API must still perform cryptographic and claim validation and then apply authorization.

## Practice exercise

1. Where should a bearer access token normally be sent in an HTTP request?
2. Why should it not be placed in a query string?
3. A token's signature fails. Is that a 401 or a 403 condition?
4. A valid principal lacks permission to delete a file. Is that a 401 or a 403 condition?

### Answers

1. In the Authorization header using the Bearer scheme, over HTTPS.
2. URLs commonly appear in logs, history, analytics, copied links, and referrer data.
3. Usually 401 because the credential is not valid for authentication.
4. Usually 403 because authentication succeeded but authorization denied the action.

## Coding challenge: fix an unsafe client request

A web client constructs /download?token=VALUE and logs the full URL when a download fails. Rewrite the request pattern and state one additional precaution.

### Challenge answer

Send the request to /download with Authorization: Bearer VALUE over HTTPS and remove the token from the URL. Redact the Authorization header from logs and ensure the token is sent only to the intended API origin; follow the provider's renewal process if it expires.

## Key takeaways

- Send bearer tokens in the Authorization header over HTTPS.
- Keep tokens out of URLs, logs, analytics, and cross-origin redirects.
- Authenticate first, then authorize the particular operation.
- Use 401 for invalid/missing credentials and 403 for authenticated-but-forbidden actions, following the API contract.

## Further reading

- [RFC 6750: OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
- [RFC 9110, Section 15.5.2: 401 Unauthorized](https://www.rfc-editor.org/rfc/rfc9110#section-15.5.2)
- [RFC 9110, Section 15.5.4: 403 Forbidden](https://www.rfc-editor.org/rfc/rfc9110#section-15.5.4)
