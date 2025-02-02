Once a CEK has been agreed on, using any [key sharing mechanism](https://github.com/a-novel-kit/jwt/wiki/Key-Sharing-(JWE)), both party should agree on an encryption algorithm.

Encryption algorithms are pretty straightforward, only requiring the CEK as an input. The only constraint is for the CEK to have the correct size.

The required CEK size for each encryption algorithm is already exposed through their preset, under the `KeyLen` field.

```go
package main

import (
	"crypto/ecdh"
	"github.com/a-novel-kit/jwt/jwe"
)

func main() {
	// Use any of the key management plugins to handle the CEK.
	var cekManager jwe.CEKManager

	// The size of the CEK is exposed through the preset. 
	// In the current example:
	// cekSize := jwe.A128GCM.KeyLen
	//
	// The CEK is usually passed to the CEK Manager, except in 
	// Key Derivation with Direct Encryption mode (CEK is directly
	// computed in this case).

	a128GCMEncrypter := jwe.NewAESGCMEncryption(
		&jwe.AESGCMEncryptionConfig{CEKManager: cekManager}, 
		jwe.A128GCM,
	)
}
```

# AES GCM

```go
package main

import (
	"crypto/ecdh"
	"github.com/a-novel-kit/jwt/jwe"
)

func main() {
	// Use any of the key management plugins to handle the CEK.
	var cekManager jwe.CEKManager

	a128GCMEncrypter := jwe.NewAESGCMEncryption(
		&jwe.AESGCMEncryptionConfig{CEKManager: cekManager},
		jwe.A128GCM,
	)
	a192GCMEncrypter := jwe.NewAESGCMEncryption(
		&jwe.AESGCMEncryptionConfig{CEKManager: cekManager}, 
		jwe.A192GCM,
	)
	a256GCMEncrypter := jwe.NewAESGCMEncryption(
		&jwe.AESGCMEncryptionConfig{CEKManager: cekManager}, 
		jwe.A256GCM,
	)
}
```

# AES CBC

```go
package main

import (
	"crypto/ecdh"
	"github.com/a-novel-kit/jwt/jwe"
)

func main() {
	// Use any of the key management plugins to handle the CEK.
	var cekManager jwe.CEKManager

	a128CBCEncrypter := jwe.NewAESCBCEncryption(
		&jwe.AESCBCEncryptionConfig{CEKManager: cekManager}, 
		jwe.A128CBCHS256,
	)
	a192CBCEncrypter := jwe.NewAESCBCEncryption(
		&jwe.AESCBCEncryptionConfig{CEKManager: cekManager}, 
		jwe.A192CBCHS384,
	)
	a256CBCEncrypter := jwe.NewAESCBCEncryption(
		&jwe.AESCBCEncryptionConfig{CEKManager: cekManager}, 
		jwe.A256CBCHS512,
	)
}
```