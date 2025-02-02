Key wrapping provides a method to securely share the CEK along with the token. In Key Wrapping mode, both party must
agree on a Key Encryption Key (KEK): this key is similar to the CEK, but instead of being used to encrypt the claims,
it creates an encrypted version of the CEK, that is sent along with the token.

Security considerations about sharing the KEK are the same as those for sharing the CEK in [Direct Key Encryption](https://github.com/a-novel-kit/jwt/wiki/Direct-Key-Encryption-(JWE)) mode. Both are symmetric key and both can be intercepted by a malicious third-party.

2 Key Wrap mechanisms are available by default: AES using default parameters and AES-GCM.

# AES-KW (Default Parameters)

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-4.4)

## A128KW

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	a128KEK, _ := generators.NewOct(jwek.A128KW.KeyLen)
	a128KWManager := jwek.NewAESKW(&jwek.AESKeyWrapSecret{CEK: cek, WrapKey: a128KEK}, jwek.A128KW)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: a128KWManager,
	}
}
```

## A192KW

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	a192KEK, _ := generators.NewOct(jwek.A192KW.KeyLen)
	a192KWManager := jwek.NewAESKW(&jwek.AESKeyWrapSecret{CEK: cek, WrapKey: a192KEK}, jwek.A192KW)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: a192KWManager,
	}
}
```

## A256KW

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	a256KEK, _ := generators.NewOct(jwek.A256KW.KeyLen)
	a256KWManager := jwek.NewAESKW(&jwek.AESKeyWrapSecret{CEK: cek, WrapKey: a256KEK}, jwek.A256KW)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: a256KWManager,
	}
}
```

# AES-GCM Key Wrapping

[JWT Doc](https://datatracker.ietf.org/doc/html/rfc7518#section-4.7)

## A128GCMKW

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	a128GCMKek, _ := generators.NewOct(jwek.A128GCMKW.KeyLen)
	a128GCMKWManager := jwek.NewAESGCMKW(
		&jwek.AESGCMKeyWrapConfig{CEK: cek, WrapKey: a128GCMKek},
		jwek.A128GCMKW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: a128GCMKWManager,
	}
}
```

## A192GCMKW

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	a192GCMKek, _ := generators.NewOct(jwek.A192GCMKW.KeyLen)
	a192GCMKWManager := jwek.NewAESGCMKW(
		&jwek.AESGCMKeyWrapConfig{CEK: cek, WrapKey: a192GCMKek},
		jwek.A192GCMKW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: a192GCMKWManager,
	}
}
```

## A256GCMKW

```go
package main

import (
	"github.com/a-novel-kit/jwt/jwe"
	"github.com/a-novel-kit/jwt/jwe/jwek"
	"github.com/a-novel-kit/jwt/jwk/generators"
)

func main() {
	cek, _ := generators.NewOct(jwe.A128GCM.KeyLen)

	a256GCMKek, _ := generators.NewOct(jwek.A256GCMKW.KeyLen)
	a256GCMKWManager := jwek.NewAESGCMKW(
		&jwek.AESGCMKeyWrapConfig{CEK: cek, WrapKey: a256GCMKek},
		jwek.A256GCMKW,
	)

	encryptionConfig := &jwe.AESGCMEncryptionConfig{
		CEKManager: a256GCMKWManager,
	}
}
```