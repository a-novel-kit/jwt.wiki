In Key Derivation with Key Wrapping mode, the result of the key derivation is used as the Key-Encryption Key (KEK), and an extra Key-Wrap operation is performed.

# ECDH Key Agreement (Key Wrap mode)

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-4.6)

This Key Agreement method uses ECDH keys. Unlike in Direct Key Agreement mode, ECDH Key Agreement with Key Wrap is agnostic to the actual encryption algorithm (as is [Key Wrapping](https://github.com/a-novel-kit/jwt/wiki/Key-Wrapping-(JWE)) itself).

## ECDHES A128KW

```go
package main

import (
	"crypto/ecdh"
	"crypto/rand"
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	ecdhProducerKey, _ := ecdh.X25519().GenerateKey(rand.Reader)

	// Recipient must share a public key ahead of the JWT operation.
	var ecdhRecipientKey *ecdh.PublicKey

	ecdhA128KWManager := jwek.NewECDHKeyAgrKW(
		&jwek.ECDHKeyAgrKWConfig{
			ProducerKey:   ecdhProducerKey,
			RecipientKey:  ecdhRecipientKey,
			ProducerInfo:  "Bob",
			RecipientInfo: "Alice",
			CEK:           cek,
		},
		jwek.ECDHESA128KW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: ecdhA128KWManager,
	}
}
```

## ECDHES A192KW

```go
package main

import (
	"crypto/ecdh"
	"crypto/rand"
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	ecdhProducerKey, _ := ecdh.X25519().GenerateKey(rand.Reader)

	// Recipient must share a public key ahead of the JWT operation.
	var ecdhRecipientKey *ecdh.PublicKey

	ecdhA192KWManager := jwek.NewECDHKeyAgrKW(
		&jwek.ECDHKeyAgrKWConfig{
			ProducerKey:   ecdhProducerKey,
			RecipientKey:  ecdhRecipientKey,
			ProducerInfo:  "Bob",
			RecipientInfo: "Alice",
			CEK:           cek,
		},
		jwek.ECDHESA192KW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: ecdhA192KWManager,
	}
}
```

## ECDHES A256KW

```go
package main

import (
	"crypto/ecdh"
	"crypto/rand"
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	ecdhProducerKey, _ := ecdh.X25519().GenerateKey(rand.Reader)

	// Recipient must share a public key ahead of the JWT operation.
	var ecdhRecipientKey *ecdh.PublicKey

	ecdhA256KWManager := jwek.NewECDHKeyAgrKW(
		&jwek.ECDHKeyAgrKWConfig{
			ProducerKey:   ecdhProducerKey,
			RecipientKey:  ecdhRecipientKey,
			ProducerInfo:  "Bob",
			RecipientInfo: "Alice",
			CEK:           cek,
		},
		jwek.ECDHESA256KW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: ecdhA256KWManager,
	}
}
```
