ECDSA algoritms use asymmetric keys. Algorithms that use ECDSA keys have specific key parameters requirements, which are exposed as presets using the `jwk.ECDSAPreset` struct.

| Preset      | Target "alg" |
| :---------- | :----------- |
| `jwk.ES256` | ES256        |
| `jwk.ES384` | ES384        |
| `jwk.ES512` | ES512        |

# Generate ECDSA key

```go
package main

import (
	"encoding/json"
	"github.com/a-novel-kit/jwt/jwk"
)

func main() {
	// If the JWK represents a public key, the private key
	// member will be nil.
	ecPrivateKey, ecPublicKey, _ := jwk.GenerateECDSA(jwk.ES256)

	// Retrieve the ECDSA keys
	privKey := ecPrivateKey.Key()
	pubKey:= ecPublicKey.Key()

	// Or serialize them to JSON.
	ecPrivateKeyJSON, _ := json.Marshal(ecPrivateKey)
	ecPublicKeyJSON, _ := json.Marshal(ecPublicKey)
}
```

# Consume ECDSA key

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

	var ecKeyJSON jwa.JWK
	_ = json.Unmarshal(rawKey, &ecKeyJSON)

	// The consumer will make sure the JSON key description
	// matches the expected key preset definition.
	// If the JWK represents a public key, the private key
	// member will be nil.	
	ecPrivateKey, ecPublicKey, _ := jwk.ConsumeECDSA(ecKeyJSON, jwk.ES256)
}
```