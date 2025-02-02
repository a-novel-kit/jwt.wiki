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