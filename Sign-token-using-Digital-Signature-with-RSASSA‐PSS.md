[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-3.5) \
[Algorithm specification](https://datatracker.ietf.org/doc/html/rfc3447)

>  The RSASSA-PSS SHA-256 digital signature for a JWS is validated as
   follows: submit the JWS Signing Input, the JWS Signature, and the
   public key corresponding to the private key used by the signer to the
   RSASSA-PSS-VERIFY algorithm using SHA-256 as the hash function and
   using MGF1 as the mask generation function with SHA-256.

# PS256

```go
package main

import (
	"crypto/rand"
	"crypto/rsa"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	// The signature size (in bytes, before re-encoding as text) is the key size (in bit),
	// divided by 8 and rounded up to the next integer.
	//
	// ⌈2048/8⌉=256 bytes.
	//
	// https://crypto.stackexchange.com/a/95882
	rsaPrivateKey, _ := rsa.GenerateKey(rand.Reader, 2048)
	ps256Signer := jws.NewRSAPSSSigner(rsaPrivateKey, jws.PS256)

	plugins := []jwt.ProducerPlugin{ps256Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})
}
```

# PS384

```go
package main

import (
	"crypto/rand"
	"crypto/rsa"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	// The signature size (in bytes, before re-encoding as text) is the key size (in bit),
	// divided by 8 and rounded up to the next integer.
	//
	// ⌈3072/8⌉=384 bytes.
	//
	// https://crypto.stackexchange.com/a/95882
	rsaPrivateKey, _ := rsa.GenerateKey(rand.Reader, 3072)
	ps384Signer := jws.NewRSAPSSSigner(rsaPrivateKey, jws.PS384)

	plugins := []jwt.ProducerPlugin{ps384Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})
}
```

# PS512

```go
package main

import (
	"crypto/rand"
	"crypto/rsa"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	// The signature size (in bytes, before re-encoding as text) is the key size (in bit),
	// divided by 8 and rounded up to the next integer.
	//
	// ⌈4096/8⌉=512 bytes.
	//
	// https://crypto.stackexchange.com/a/95882
	rsaPrivateKey, _ := rsa.GenerateKey(rand.Reader, 4096)
	ps512Signer := jws.NewRSAPSSSigner(rsaPrivateKey, jws.PS512)

	plugins := []jwt.ProducerPlugin{ps512Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})
}
```
