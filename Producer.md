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