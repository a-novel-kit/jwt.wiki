Per the [specification](https://datatracker.ietf.org/doc/html/rfc7516):

> JSON Web Encryption (JWE) represents encrypted content using
> JSON-based data structures. Cryptographic algorithms and identifiers
> for use with this specification are described in the separate JSON
> Web Algorithms (JWA) specification and IANA registries defined by
> that specification. Related digital signature and Message
> Authentication Code (MAC) capabilities are described in the separate
> JSON Web Signature (JWS) specification.

*Bob sends data to Alice. This data is sensitive, so Bob must ensure that no third party will eavesdrop on it.*

*Bob encrypts the data using a symmetric Content-Encryption Key (CEK). He then forwards this key to Alice, using a
secure channel. When he sends the packet moments later, he encrypted it so only someone that has access to the CEK,
like Alice, can decrypt it.*

Token Encryption is a 2-step process, between the producer and the recipient:

- [**Key sharing**](https://github.com/a-novel-kit/jwt/wiki/Key-Sharing-(JWE)): both party agree on a way to share a Content-Encryption Key (CEK). This method is described in the "alg" header of the JWT.
- [**Encryption**](- [Content Encryption](https://github.com/a-novel-kit/jwt/wiki/Content-Encryption-(JWE))): both party agree on an algorithm used to encrypt the claims of the token. This algorithm takes the CEK as an input, and can either produce or decode claims. This algorithm is described in the "enc" header of the JWT.

```go
package main

import (
	"context"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	// The first argument is the public key. You might keep it for later use.
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	// Configure the Key Sharing step.
	cekManager := jwek.NewDirectKeyEncryption(cek)
	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: cekManager,
	}

	plugins := []jwt.ProducerPlugin{
		jwe.NewAESGCMEncryption(encryptionConfig, jwe.A128GCM),
	}

	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[ENCRYPTED_KEY].[INITILIZATION_VECTOR].[CIPHER_TEXT].[AUTHENTICATION_TAG]
	fmt.Println(token.String())
}
```