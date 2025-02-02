[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-4.5)

This is the most basic key sharing mechanism. No algorithm is applied whatsoever, instead the CEK is directly shared
between the producer and the recipient. Sharing the CEK must be done through a secure channel, prior to any JWT
operation.

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)
	cekManager := jwek.NewDirectKeyEncryption(cek)

	// In the case of Direct Key Encryption, the CEK is shared ahead of the JWT operation. 
	// The [ENCRYPTED_KEY] part is empty.
	// [HEADER]..[INITILIZATION_VECTOR].[CIPHER_TEXT].[AUTHENTICATION_TAG]
	// https://datatracker.ietf.org/doc/html/rfc7518#section-4.5
	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: cekManager,
	}
}
```