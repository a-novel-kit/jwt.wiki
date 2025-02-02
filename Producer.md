```go
package main

import (
	"context"
	"fmt"
	"github.com/a-novel-kit/jwt"
)

func main() {
	// All it takes to create a token:
	//  1 - Create a producer.
	//  2 - Create claims.
	//  3 - Pass claims to the producer.
	producer := jwt.NewProducer(jwt.ProducerConfig{})
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// eyJhbGciOiJub25lIn0.eyJmb28iOiJiYXIifQ
	fmt.Println(token.String())
}
```

JWT Producers can perform the following operations. More operations may be permitted by adding custom extensions.

- [Signing](https://github.com/a-novel-kit/jwt/wiki/Sign-tokens-(JWS)) provides a way for third party recipients, that have access to your public keys, to ensure the claims were created by you.
- [Encryption](https://github.com/a-novel-kit/jwt/wiki/Encrypt-tokens-(JWE)) provides a way to encrypt data between you and the recipient, so only the recipient can decrypt the claims.

Those operations are exclusive: because they share different token structure and conflicting requirements, you can only perform one or the other. Attempting to create a producer with multiple, incompatible operations will result in errors.

# Claims customization

By default, a Producer will encode your claims as-is, without processing. This may be useful, but the JWT specification provides a [set of registered claims](http://datatracker.ietf.org/doc/html/rfc7519#section-4.1). You can handle those yourself, however, if you want to avoid mistakes, you may use the optional claims configuration of the producer interface to set them automatically.

```go
package main

import (
	"context"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/google/uuid"
	"time"
)

func main() {
	// When passing a ClaimsProducerConfig object, your custom
	// claims are automatically wrapped using the registered
	// IANA claims.
	producer := jwt.NewProducer(jwt.ProducerConfig{
		ClaimsConfig: &jwt.ClaimsProducerConfig{
			// Target config is used to set the issuer, 
			// audience and subject of the token.
			TargetConfig: jwt.TargetConfig{
				Issuer:   "Bob",
				Audience: "Alice",
				Subject:  "admin-auth",
			},
			// Automatically set expiration field on the token.
			TTL: time.Hour,
		},
	})
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	fmt.Println(token.String())
}
```

Passing the `ClaimsProducerConfig` will also automatically take care of fields that do not require particular configuration. `nbf`, `iat` and `jti` are automatically set, so you don't need to think about it. If you require more control, its best to not use the default configuration and set those yourself. 