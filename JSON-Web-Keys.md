[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7517)

Handling secret keys is the most important security aspect for managing JSON Web Tokens. Secret keys must be saved in secure places, while public keys can be exposed to recipients. Sharing symmetric keys MUST be handled with care.

Available JSON keys are:
- [AES](https://github.com/a-novel-kit/jwt/wiki/AES-(JWK))
- [HMAC](https://github.com/a-novel-kit/jwt/wiki/HMAC-(JWK))
- [ECDH](https://github.com/a-novel-kit/jwt/wiki/ECDH-(JWK))
- [ECDSA](https://github.com/a-novel-kit/jwt/wiki/ECDSA-(JWK))
- [ED25519](https://github.com/a-novel-kit/jwt/wiki/ED25519-(JWK))
- [RSA](https://github.com/a-novel-kit/jwt/wiki/RSA-(JWK))