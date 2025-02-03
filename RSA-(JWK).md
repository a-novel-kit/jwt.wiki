RSASSA algoritms use asymmetric keys. Algorithms that use RSASSA have specific key parameters requirements, which are exposed as presets using the `jwk.RSAPreset` struct.

*Key Enc presets (KEK)*

| Preset           | Target "alg" |
| :--------------- | :----------- |
| `jwk.RSAOAEP`    | RSA-OAEP     |
| `jwk.RSAOAEP256` | RSA-OAEP-256 |

*Digital Signature presets*

| Preset      | Target "alg" |
| :---------- | :----------- |
| `jwk.RS256` | RS256        |
| `jwk.RS384` | RS384        |
| `jwk.RS512` | RS512        |
| `jwk.PS256` | PS256        |
| `jwk.PS384` | PS384        |
| `jwk.PS512` | PS512        |

# Generate RSA key

```go
package main

import (
	"encoding/json"
	"github.com/a-novel-kit/jwt/jwk"
)

func main() {
	// If the JWK represents a public key, the private key
	// member will be nil.
	rsaPrivateKey, rsaPublicKey, _ := jwk.GenerateRSA(jwk.RS256)

	// Retrieve the ECDSA keys
	privKey := rsaPrivateKey.Key()
	pubKey:= rsaPublicKey.Key()

	// Or serialize them to JSON.
	rsaPrivateKeyJSON, _ := json.Marshal(rsaPrivateKey)
	rsaPublicKeyJSON, _ := json.Marshal(rsaPublicKey)
}
```

# Consume RSA key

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

	var rsaKeyJSON jwa.JWK
	_ = json.Unmarshal(rawKey, &rsaKeyJSON)

	// The consumer will make sure the JSON key description
	// matches the expected key preset definition.
	// If the JWK represents a public key, the private key
	// member will be nil.	
	rsaPrivateKey, rsaPublicKey, _ := jwk.ConsumeRSA(rsaKeyJSON, jwk.RS256)
}
```