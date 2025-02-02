Per the [specification](https://datatracker.ietf.org/doc/html/rfc7515):

> JSON Web Signature (JWS) represents content secured with digital
> signatures or Message Authentication Codes (MACs) using JSON-based
> data structures. Cryptographic algorithms and identifiers for use
> with this specification are described in the separate JSON Web
> Algorithms (JWA) specification and an IANA registry defined by that
> specification. Related encryption capabilities are described in the
> separate JSON Web Encryption (JWE) specification.

*Bob sends data to Alice. Alice then forwards it to Bob friend's John. John needs a way to ensure that the data packet
he received from Alice was indeed created by Bob.*

*When Bob created the packet, he appended a signature to it, using a private key. A signature
is computed from the data in the packet and the private key. Bob shares a public version of the key used to create
the signature. Then, using this public key, John can apply it against the signature and the data packet he received.*

*If the data packet has been modified by Alice, or the signature was not created using Bob's private key, then the
authentication will fail. If it works, John can be assured the data packet was created by no other than Bob itself
(or at least, someone that has access to its private key).*

Every signature algorithm is based on a private/public key pair. Most algorithms use asymmetric keys (where the
public key only contains a subset of the private key information): the private key is kept secret to
the producer, while the recipients can only access the public key. Some algorithms, however, use symmetric keys
(like HMAC): in this case, the same key is shared by the producer and recipient, and both can either sign or verify
tokens.

```go
package main

import (
	"context"
	"crypto/ed25519"
	"crypto/rand"
	"fmt"
	"github.com/a-novel-kit/jwt"
	"github.com/a-novel-kit/jwt/jws"
)

func main() {
	// The first argument is the public key. You might keep it for later use.
	_, secretKey, _ := ed25519.GenerateKey(rand.Reader)

	plugins := []jwt.ProducerPlugin{
		jws.NewED25519Signer(secretKey),
	}

	producer := jwt.NewProducer(jwt.ProducerConfig{Plugins: plugins})

	// Process is exactly the same.
	claims := map[string]any{"foo": "bar"}
	token, _ := producer.Issue(context.Background(), claims, nil)

	// [HEADER].[CLAIMS].[SIGNATURE]
	fmt.Println(token.String())
}
```

Available algorithms:
- [HMAC](https://github.com/a-novel-kit/jwt/wiki/Sign-Token--(JWS)-%E2%80%90-HMAC)
- [RSASSA PKCS1-v1_5](https://github.com/a-novel-kit/jwt/wiki/Sign-token-using-Digital-Signature-with-RSASSA%E2%80%90PKCS1%E2%80%90v1_5)
- [ECDSA](https://github.com/a-novel-kit/jwt/wiki/Sign-token-using-Digital-Signature-with-ECDSA)
- [RSASSA-PSS](https://github.com/a-novel-kit/jwt/wiki/Sign-token-using-Digital-Signature-with-RSASSA%E2%80%90PSS)
- [Edwards‐Curve Digital Signature Algorithm (EdDSA)](https://github.com/a-novel-kit/jwt/wiki/Sign-token-using-Edwards%E2%80%90Curve-Digital-Signature-Algorithm-(EdDSA))