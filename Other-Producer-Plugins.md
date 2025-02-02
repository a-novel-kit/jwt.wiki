Additionally to JWS and JWE algorithms, the JWT package provides smaller algorithms to further customize your tokens.

# Embed Key

The standard JSON Web Token header defines fields for embedding public keys.

```go
package main

import (
	"context"
	"fmt"
	"github.com/a-novel-kit/jwt"
)

func main() {
	staticPlugins := []jwt.ProducerStaticPlugin{
		jwt.NewKeyEmbedder(jwt.KeyEmbedderConfig{
			// Each parameter is optional.
			URL: "https://www.myapp.com/keys"
			KID: "key-id",
			Key: &jwa.JWK{...},
		})
	},

	producer := jwt.NewProducer(jwt.ProducerConfig{
		StaticPlugins: staticPlugins, 
	})
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// eyJhbGciOiJub25lIn0.eyJmb28iOiJiYXIifQ
	fmt.Println(token.String())
}
```