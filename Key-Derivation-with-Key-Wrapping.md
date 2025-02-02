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

# PBES2 Key Derivation

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-4.8)

PBES2 implements a key-derivation method based on a password, rather than a private/public key pair.

## PBES2 A128KW (using SHA 256)

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	// Password only known to the recipient.
	var password string

	pbes2A128KWManager := jwek.NewPBES2KeyAgrKW(
		&jwek.PBES2KeyAgrKWConfig{
			Iterations: 4096,
			SaltSize:   32,
			Secret:     password,
			CEK:        cek,
		},
		jwek.PBES2A128KW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: pbes2A128KWManager,
	}
}
```

## PBES2 A192KW (using SHA 384)

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	// Password only known to the recipient.
	var password string

	pbes2A192KWManager := jwek.NewPBES2KeyAgrKW(
		&jwek.PBES2KeyAgrKWConfig{
			Iterations: 4096,
			SaltSize:   32,
			Secret:     password,
			CEK:        cek,
		},
		jwek.PBES2A192KW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: pbes2A192KWManager,
	}
}
```

## PBES2 A256KW (using SHA 512)

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	// Password only known to the recipient.
	var password string

	pbes2A256KWManager := jwek.NewPBES2KeyAgrKW(
		&jwek.PBES2KeyAgrKWConfig{
			Iterations: 4096,
			SaltSize:   32,
			Secret:     password,
			CEK:        cek,
		},
		jwek.PBES2A256KW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: pbes2A256KWManager,
	}
}
```
