AES uses symmetric keys to perform its operations. Algorithms that use AES keys have specific key-size requirements, which are exposed as presets using the `jwk.AESPreset` struct.

*Encryption presets (CEK)*

| Preset        | Target "enc"  |
| :------------ | :------------ |
| `jwk.A128CBC` | A128CBC-HS256 |
| `jwk.A192CBC` | A192CBC-HS384 |
| `jwk.A256CBC` | A256CBC-HS512 |
| `jwk.A128GCM` | A128GCM       |
| `jwk.A192GCM` | A192GCM       |
| `jwk.A256GCM` | A256GCM       |

*Key Wrap presets (KEK)*

| Preset          | Target "alg" |
| :-------------- | :----------- |
| `jwk.A128KW`    | A128KW       |
| `jwk.A192KW`    | A192KW       |
| `jwk.A256KW`    | A256KW       |
| `jwk.A128GCMKW` | A128GCMKW    |
| `jwk.A192GCMKW` | A192GCMKW    |
| `jwk.A256GCMKW` | A256GCMKW    |

# Generate AES key

```go
package main

import (
	"encoding/json"
	"github.com/a-novel-kit/jwt/jwk"
)

func main() {
	aesKey, _ := jwk.GenerateAES(jwk.A128CBC)

	// Retrieve the AES key
	cek := aesKey.Key()

	// Or serialize it to JSON.
	aesKeyJSON, _ := json.Marshal(aesKey)
}
```

# Consume AES key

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

	var aesKeyJSON jwa.JWK
	_ = json.Unmarshal(rawKey, &aesKeyJSON)

	// The consumer will make sure the JSON key description
	// matches the expected key preset definition.
	aesKey, _ := jwk.ConsumeAES(aesKeyJSON, jwk.A128CBC)
}
```