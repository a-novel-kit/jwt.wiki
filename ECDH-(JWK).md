Elliptic Curve Diffie Hellman algoritms use asymmetric keys. There is no requirement whatsoever about ECDH key parameters.

# Generate ECDH Key

```go
package main

import (
	"encoding/json"
	"github.com/a-novel-kit/jwt/jwk"
)

func main() {
	// If the JWK represents a public key, the private key
	// member will be nil.
	ecdhPrivateKey, ecdhPublicKey, _ := jwk.GenerateECDH()

	// Retrieve the ECDH keys
	privKey := ecdhPrivateKey.Key()
	pubKey:= ecdhPublicKey.Key()

	// Or serialize them to JSON.
	ecdhPrivateKeyJSON, _ := json.Marshal(ecdhPrivateKey)
	ecdhPublicKeyJSON, _ := json.Marshal(ecdhPublicKey)
}
```

# Consume ECDH Key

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

	var ecdhKeyJSON jwa.JWK
	_ = json.Unmarshal(rawKey, &ecdhKeyJSON)

	// The consumer will make sure the JSON key description
	// matches the expected key definition.
	// If the JWK represents a public key, the private key
	// member will be nil.	
	ecdhPrivateKey, ecdhPublicKey, _ := jwk.ConsumeECDH(ecdhKeyJSON)
}
```