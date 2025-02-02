[JWT Doc](https://datatracker.ietf.org/doc/html/rfc8032#section-3.3)

```go
package main

import (
	"crypto/ed25519"
	"crypto/rand"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	_, ed25519PrivateKey, _ := ed25519.GenerateKey(rand.Reader)
	ed25519Signer := jws.NewED25519Signer(ed25519PrivateKey)

	plugins := []jwt.ProducerPlugin{ed25519Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})
}
```