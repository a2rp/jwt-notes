# Chapter 001: Understand JWT and Why It Exists

## Goals

By the end of this chapter, you can explain what a JSON Web Token (JWT) represents, why an application might use one, and what a signed token does not guarantee.

## 1. The basic idea

A JWT is a compact format for carrying a set of statements, called claims, between systems. A claim could say who the subject is, who issued the token, or when it expires. The format is standardized in [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519).

Think of a token as a package that travels with a request. The receiver needs a reliable way to decide whether the package was issued by a trusted party and whether it is still acceptable. A JWT can carry claims and cryptographic protection, but your application must still define who may issue it, who may accept it, and what each claim means.

JWT is often pronounced like “jot.” The letters stand for **JSON Web Token**.

## 2. A small request story

Imagine that Mina signs in to a music app. The app checks her password. After successful authentication, a trusted server may issue a short-lived access token. Mina's client sends that token with a later request to read her playlists. The API checks the token before returning data.

A simplified flow is:

1. The client sends sign-in credentials over HTTPS.
2. The identity service checks those credentials.
3. The service issues a token intended for a particular API.
4. The client sends the token in an Authorization header.
5. The API validates the token and then applies its authorization rules.

The token is not the password and should not contain the password. The API must not treat “the client sent a token” as proof by itself. It must validate the token under rules chosen by the application.

## 3. Example claims

Here is a teaching example of a JSON claims object:

~~~json
{
  "iss": "https://login.example.test",
  "sub": "user-482",
  "aud": "playlist-api",
  "exp": 2000000000,
  "scope": "playlist:read"
}
~~~

The names iss, sub, aud, and exp are registered claim names. In plain language, this example says: “the trusted login service issued this for subject user-482, intended for playlist-api, and it expires at a particular time.” The scope value is an application-specific claim. Later chapters explain how to validate and use each one.

This JSON by itself is **not** a JWT. A compact signed JWT commonly has three Base64url-encoded pieces separated by periods: a protected header, a claims set, and a signature. The signature is computed over the first two encoded pieces using a key and an algorithm. You cannot safely invent the signature by hand.

## 4. A token is not automatically secret

A signed JWT is usually readable by anyone who obtains it. Base64url is an encoding, not encryption. The signature can help a verifier detect changes, but it does not hide the payload. Therefore:

- Do not put passwords, API keys, private notes, or unnecessary personal information in a normal signed JWT.
- Do not log complete bearer tokens.
- Send tokens only over HTTPS and keep them out of URLs where possible.
- Treat a stolen, unexpired bearer token as a credential until it expires or is otherwise rejected.

Encryption is a separate JOSE format called JWE. It is not implied just because something is called a JWT. We study the formats later.

## 5. Why use a JWT?

A JWT can be useful when one service issues a compact token and another service needs to verify it without looking up a session for every request. Public-key signatures can let an issuer keep a private signing key while multiple APIs verify with a public key. The token can also carry a small amount of information useful to the receiver.

There are trade-offs. A server-side session is often easier to revoke immediately and can keep more state under server control. A JWT can become large, be difficult to revoke before expiration, and expose its readable claims to whoever receives it. A token-based design still needs key management, expiration, validation, storage, and incident-response plans.

JWT is a format, not a requirement. Choose it only when its properties solve a real problem in your application.

## 6. Common beginner misunderstandings

| Misunderstanding | Correction |
|---|---|
| “JWT means the contents are encrypted.” | A signed JWS payload is readable. Signing protects integrity, not secrecy. |
| “I decoded it, so I verified it.” | Decoding is inspection. Verification needs the correct key and allowed algorithm. |
| “The token says admin, so the user is admin.” | Claims are untrusted until validated, and authorization policy must still be applied. |
| “JWT is always better than sessions.” | Sessions may be simpler, easier to revoke, and more appropriate for many apps. |
| “A valid signature means every claim is acceptable.” | The app must also check issuer, audience, time, token type, and its own required claims. |

## Practice exercise

For each statement, decide whether it is true or false.

1. A JWT is a format for carrying claims.
2. Base64url encoding hides claims from users.
3. A valid signature automatically means the token was meant for your API.
4. An application must decide which issuer and audience it trusts.
5. Every application should use JWT instead of a server-side session.

### Answers

1. **True.** Claims are the statements represented by the token.
2. **False.** Encoding makes bytes suitable for compact transport; it does not make them secret.
3. **False.** The receiver must validate the audience and other required claims as well as the signature.
4. **True.** Trust is an application policy, not something the token decides for itself.
5. **False.** The right design depends on the application's requirements and threats.

## Coding challenge: inspect without trusting

Given this decoded teaching payload, write down three facts you can read and two facts you still cannot safely conclude:

~~~json
{
  "sub": "user-482",
  "aud": "playlist-api",
  "exp": 2000000000,
  "role": "listener"
}
~~~

### Challenge answer

I can read the subject string, the audience string, and the numeric expiration value. I still cannot conclude that a trusted issuer created it, because I have not verified a signature. I also cannot conclude that the token is currently valid for my real API: I have not checked its issuer, actual time, allowed algorithm, required token type, or the API's authorization policy. The example timestamp is only data until proper validation gives it meaning.

## Key takeaways

- JWT is a compact claims format, not a complete authentication system.
- A normal signed JWT is readable; signature and encryption are different protections.
- Validation is more than decoding and more than checking a signature.
- JWTs are useful in some designs, while server-side sessions remain a strong option in others.

## Further reading

- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
