HMAC uses symmetric keys to perform its operations. Algorithms that use HMAC keys have specific key-size requirements, which are exposed as presets using the `jwk.HMACPreset` struct.

| Preset      | Target "alg" |
| :---------- | :----------- |
| `jwk.HS256` | HS256        |
| `jwk.HS384` | HS384        |
| `jwk.HS512` | HS512        |

# Generate HMAC key

```go
package main

import (
	"encoding/json"
	"github.com/a-novel-kit/jwt/jwk"
)

func main() {
	hmacKey, _ := jwk.GenerateHMAC(jwk.HS512)

	// Retrieve the AES key
	key := hmacKey.Key()

	// Or serialize it to JSON.
	hmacKeyJSON, _ := json.Marshal(hmacKey)
}
```

# Consume HMAC key

```go
package main

import (
	"encoding/json"
	"github.com/a-novel-kit/jwa"
	"github.com/a-novel-kit/jwt/jwk"
)

func main() {
	// Retrieve the serialized key from a source.
	var rawKey []byte

	var hmacKeyJSON jwa.JWK
	_ = json.Unmarshal(rawKey, &hmacKeyJSON)

	// The consumer will make sure the JSON key description
	// matches the expected key preset definition.
	hmacKey, _ := jwk.ConsumeHMAC(hmacKeyJSON, jwk.HS512)
}
```