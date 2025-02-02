# Sign token using Digital Signature with ECDSA

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-3.4) \
[Algorithm specification](http://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-4.pdf)

>  The Elliptic Curve Digital Signature Algorithm (ECDSA) provides
   for the use of Elliptic Curve Cryptography, which is able to provide
   equivalent security to RSA cryptography but using shorter key sizes
   and with greater processing speed for many operations.  This means
   that ECDSA digital signatures will be substantially smaller in terms
   of length than equivalently strong RSA digital signatures.

# ES256

```go
package main

import (
	"context"
	"crypto/elliptic"
	"crypto/rand"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	ec256PrivateKey, _ := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
	ec256Signer := jws.NewECDSASigner(ec256PrivateKey, jws.ES256)

	plugins := []jwt.ProducerPlugin{ec256Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```

# ES384

```go
package main

import (
	"context"
	"crypto/elliptic"
	"crypto/rand"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	ec384PrivateKey, _ := ecdsa.GenerateKey(elliptic.P384(), rand.Reader)
	ec384Signer := jws.NewECDSASigner(ec384PrivateKey, jws.ES384)

	plugins := []jwt.ProducerPlugin{ec384Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```

# ES512

```go
package main

import (
	"context"
	"crypto/elliptic"
	"crypto/rand"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	ec512PrivateKey, _ := ecdsa.GenerateKey(elliptic.P521(), rand.Reader)
	ec512Signer := jws.NewECDSASigner(ec512PrivateKey, jws.ES512)

	plugins := []jwt.ProducerPlugin{ec512Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```