In Direct Key Derivation mode, the result of the key derivation is used as the CEK, without extra steps.

# ECDH Key Agreement

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-4.6)

This Key Agreement method uses ECDH keys.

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
	// No CEK requires to be generated beforehand, as its value will result from the key derivation process.
	producerKey, _ := ecdh.X25519().GenerateKey(rand.Reader)

	// Recipient must share a public key ahead of the JWT operation.
	var recipientKey *ecdh.PublicKey

	ecdhA128CBCManager := jwek.NewECDHKeyAgr(
		&jwek.ECDHKeyAgrConfig{
			ProducerKey:   producerKey,
			RecipientKey:  recipientKey,
			ProducerInfo:  "Bob",
			RecipientInfo: "Alice",
		},
		jwek.ECDHESA128CBC,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: ecdhA128CBCManager,
	}
}
```

A ECDH Key Agreement requires 4 parameters:
 
 - The current party (Producer) private key
 - A shared public key from the other party (Recipient)
 - A ProducerInfo is a string identifying the producer, used to authenticate the encrypted CEK
 - A RecipientInfo is a string identifying the recipient, used to authenticate the encrypted CEK

It also requires to specify the target of the derived key, since each encryption plugin has specific requirements about the length of the CEK.

| Preset               | Target "enc"  | Related encryption plugin / preset               |
| :------------------- | :------------ | :----------------------------------------------- |
| `jwek.ECDHESA128CBC` | A128CBC-HS256 | `NewAESCBCEncryption` with `A128CBCHS256` preset |
| `jwek.ECDHESA192CBC` | A192CBC-HS384 | `NewAESCBCEncryption` with `A192CBCHS384` preset |
| `jwek.ECDHESA256CBC` | A256CBC-HS512 | `NewAESCBCEncryption` with `A256CBCHS512` preset |
| `jwek.ECDHESA128GCM` | A128GCM       | `NewAESGCMEncryption` with `A128GCM` preset      |
| `jwek.ECDHESA192GCM` | A192GCM       | `NewAESGCMEncryption` with `A192GCM` preset      |
| `jwek.ECDHESA256GCM` | A256GCM       | `NewAESGCMEncryption` with `A256GCM` preset      |

If a ECDH Key Derivation is set with an incompatible Encryption plugin, generating a token will throw `jwt.ErrConflictingHeader`.