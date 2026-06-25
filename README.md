# 🔐 JWT Playground

> **Decode a JWT, edit it, re-sign it with *real* HMAC-SHA256, then watch a Spring Security resource server validate it** — signature, expiry, scopes. Tamper with the payload or let the token expire and watch it get rejected with a `401`/`403`. Runs 100% in your browser, no backend.

<p align="center">
  <a href="https://dev48v.github.io/jwt-flow/"><b>▶ Live demo</b></a> &nbsp;·&nbsp;
  <a href="#what-makes-this-different">Real crypto, not faked</a> &nbsp;·&nbsp;
  <a href="#run-it-locally">Run locally</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-818cf8" />
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-0-818cf8" />
  <img alt="Web Crypto" src="https://img.shields.io/badge/Web%20Crypto-HMAC--SHA256-22d3ee" />
</p>

---

## What makes this different

Most JWT explainers *fake* the signature — they show you `xxx.yyy.zzz` and hand-wave "and then it's verified." This one **actually runs the crypto** with the [Web Crypto API](https://developer.mozilla.org/docs/Web/API/Web_Crypto_API):

- Edit the payload, click **Re-sign**, and a genuine `HMAC-SHA256` is computed over `base64url(header).base64url(payload)` with your secret.
- The verifier **recomputes** the HMAC and compares — so if you tamper with the payload without re-signing, it really does say *invalid signature*.
- Change the secret and verification fails, exactly like a real key mismatch.

It's `jwt.io`'s decode panel + a live Spring Security validation flow, in one file.

## Features

- **Live decoder** — header / payload / signature, colour-coded, updates as you type.
- **Editable payload + real re-sign** (HMAC-SHA256 via Web Crypto).
- **Claims explained** — `iss`, `sub`, `aud`, `exp`, `iat`, `nbf`, `scope` with plain-English meaning and a live *valid-for / expired-ago* badge.
- **Resource-server flow** with 4 scenarios — valid (`200`), tampered (`401`), expired (`401`), missing scope (`403`) — animated through the real Spring Security chain.
- **Zero dependencies.** One `index.html`. Works offline.

## How a Spring resource server validates a token

What the flow animates, in order:

1. **BearerTokenAuthenticationFilter** pulls the token out of the `Authorization: Bearer …` header.
2. **JwtDecoder** (`NimbusJwtDecoder`) parses it and **verifies the signature** against the key. Wrong signature → `401`.
3. **OAuth2TokenValidators** check `exp` / `nbf` / `iss` / `aud`. Expired → `401`.
4. **Authorization** (`@PreAuthorize`, scope/role checks) decides if the bearer may call *this* endpoint. Missing scope → `403`.
5. **Controller** finally runs and returns `200`.

The key insight: **signature, expiry and authorization are three separate gates** — a token can be perfectly signed and still be rejected for being expired or under-scoped.

## Run it locally

```bash
open index.html          # macOS
start index.html         # Windows
python -m http.server 8000   # or serve it → http://localhost:8000
```

## Security note

This is a **learning tool**. It only handles symmetric `HS256` (shared secret) so it can demo signing entirely client-side. Production resource servers usually verify `RS256`/`ES256` with the issuer's *public* key (via JWKS) and never hold the signing key. Never paste a real production token into any web page — including this one.

## Contributing

Ideas: RS256 with a generated keypair, a JWKS fetch demo, refresh-token rotation, an "attack" mode (alg:none, key confusion). PRs welcome.

**If this made JWTs click for you, a ⭐ helps others find it.**

## License

MIT © [dev48v](https://github.com/dev48v)
