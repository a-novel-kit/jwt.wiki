# Sign token using Digital Signature with RSASSA-PKCS1-v1_5

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-3.3) \
[Algorithm specification](https://datatracker.ietf.org/doc/html/rfc3447)

>  The RSASSA-PKCS1-v1_5 SHA-256 digital signature for a JWS is
   validated as follows: submit the JWS Signing Input, the JWS
   Signature, and the public key corresponding to the private key used
   by the signer to the RSASSA-PKCS1-v1_5-VERIFY algorithm using SHA-256
   as the hash function.

```go
package main

import (
	"context"
	"crypto/rand"
	"crypto/rsa"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	rsaPrivateKey, _ := rsa.GenerateKey(rand.Reader, 2048)
	rs256Signer := jws.NewRSASigner(rsaPrivateKey, jws.RS256)
	rs384Signer := jws.NewRSASigner(rsaPrivateKey, jws.RS384)
	rs512Signer := jws.NewRSASigner(rsaPrivateKey, jws.RS512)

	plugins := []jwt.ProducerPlugin{rs256Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```
