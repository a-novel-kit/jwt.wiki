# Sign token using Digital Signature with RSASSA-PKCS1-v1_5

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-3.3) \
[Algorithm specification](https://datatracker.ietf.org/doc/html/rfc3447)

>  The RSASSA-PKCS1-v1_5 SHA-256 digital signature for a JWS is
   validated as follows: submit the JWS Signing Input, the JWS
   Signature, and the public key corresponding to the private key used
   by the signer to the RSASSA-PKCS1-v1_5-VERIFY algorithm using SHA-256
   as the hash function.

# RS256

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
	// The signature size (in bytes, before re-encoding as text) is the key size (in bit), divided by 8 and rounded up
	// to the next integer.
	//
	// ⌈2048/8⌉=256 bytes.
	//
	// https://crypto.stackexchange.com/a/95882
	rsaPrivateKey, _ := rsa.GenerateKey(rand.Reader, 2048)
	rs256Signer := jws.NewRSASigner(rsaPrivateKey, jws.RS256)

	plugins := []jwt.ProducerPlugin{rs256Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```

# RS384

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
	// The signature size (in bytes, before re-encoding as text) is the key size (in bit), divided by 8 and rounded up
	// to the next integer.
	//
	// ⌈3072/8⌉=384 bytes.
	//
	// https://crypto.stackexchange.com/a/95882
	rsaPrivateKey, _ := rsa.GenerateKey(rand.Reader, 3072)
	rs384Signer := jws.NewRSASigner(rsaPrivateKey, jws.RS384)

	plugins := []jwt.ProducerPlugin{rs384Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```

# RS512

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
	// The signature size (in bytes, before re-encoding as text) is the key size (in bit), divided by 8 and rounded up
	// to the next integer.
	//
	// ⌈4096/8⌉=512 bytes.
	//
	// https://crypto.stackexchange.com/a/95882
	rsaPrivateKey, _ := rsa.GenerateKey(rand.Reader, 4096)
	rs512Signer := jws.NewRSASigner(rsaPrivateKey, jws.RS512)

	plugins := []jwt.ProducerPlugin{rs512Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```
