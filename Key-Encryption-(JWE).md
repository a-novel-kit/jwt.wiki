Similar to [Key Wrapping](https://github.com/a-novel-kit/jwt/wiki/Key-Wrapping-(JWE)), Key Encryption shares an encrypted version of the CEK in the token.
However, it uses a more secure asymmetric public/private key pair, replacing the symmetric KEK shared
during the Key Wrapping process.

In Key Encryption mode, the recipient is the holder of the private key. It shares a public version of the key with the
producer. The producer uses that public key to encrypt the CEK. Then, only the recipient with the correct private key
is able to decode it.

# RSA-OAEP

```go
package main

import (
	"crypto/rsa"
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	// Public key received from the recipient.
	var rsaPublicKey *rsa.PublicKey

	rsaOAEPManager := jwek.NewRSAOAEPKeyEnc(
		&jwek.RSAOAEPKeyEncConfig{CEK: cek, EncKey: rsaPublicKey},
		jwek.RSAOAEP,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: rsaOAEPManager,
	}
}
```

# RSA-OAEP-256

```go
package main

import (
	"crypto/rsa"
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	// Public key received from the recipient.
	var rsaPublicKey *rsa.PublicKey

	rsaOAEPManager := jwek.NewRSAOAEPKeyEnc(
		&jwek.RSAOAEPKeyEncConfig{CEK: cek, EncKey: rsaPublicKey},
		jwek.RSAOAEP256,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: rsaOAEPManager,
	}
}
```