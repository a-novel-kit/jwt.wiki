# Sign token using HMAC with SHA-2 functions

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-3.2) \
[Algorithm explanation](https://datatracker.ietf.org/doc/html/rfc2104)

>  Hash-based Message Authentication Codes (HMACs) enable one to use a
   secret plus a cryptographic hash function to generate a MAC.  This
   can be used to demonstrate that whoever generated the MAC was in
   possession of the MAC key.

```go
package main

import (
	"crypto/ecdsa"
	"crypto/ed25519"
	"crypto/elliptic"
	"crypto/rand"
	"crypto/rsa"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	// Signature using HMAC with SHA-2.
	// https://datatracker.ietf.org/doc/html/rfc7518#section-3.2
	hmacKey, _ := generators.NewOct(256)
	hs256Signer := jws.NewHMACSigner(hmacKey, jws.HS256)
	hs384Signer := jws.NewHMACSigner(hmacKey, jws.HS384)
	hs512Signer := jws.NewHMACSigner(hmacKey, jws.HS512)
}
```
