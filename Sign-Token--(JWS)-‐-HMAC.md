# Sign token using HMAC with SHA-2 functions

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-3.2) \
[Algorithm specification](https://datatracker.ietf.org/doc/html/rfc2104)

>  Hash-based Message Authentication Codes (HMACs) enable one to use a
   secret plus a cryptographic hash function to generate a MAC.  This
   can be used to demonstrate that whoever generated the MAC was in
   possession of the MAC key.

# HS256

```go
package main

import (
	"context"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	// If the key is more than 64 bytes long, it is hashed (using SHA-256) to derive a 32-byte key.
	// https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hmacsha256.-ctor?view=net-9.0
	hmacKey, _ := generators.NewOct(64)
	hs256Signer := jws.NewHMACSigner(hmacKey, jws.HS256)

	plugins := []jwt.ProducerPlugin{hs256Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```

# HS384

```go
package main

import (
	"context"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	// If the key is more than 128 bytes long, it is hashed (using SHA-384) to derive a 48-byte key.
	// https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hmacsha384.-ctor?view=net-9.0
	hmacKey, _ := generators.NewOct(128)
	hs384Signer := jws.NewHMACSigner(hmacKey, jws.HS384)

	plugins := []jwt.ProducerPlugin{hs384Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```

# HS512

```go
package main

import (
	"context"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwk/generators"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	// If the key is more than 128 bytes long, it is hashed (using SHA-512) to derive a 64-byte key.
	// https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.hmacsha512.-ctor?view=net-9.0
	hmacKey, _ := generators.NewOct(128)
	hs512Signer := jws.NewHMACSigner(hmacKey, jws.HS512)

	plugins := []jwt.ProducerPlugin{hs512Signer}
	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```
