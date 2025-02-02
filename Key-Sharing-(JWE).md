Key sharing is the operation of passing a Content-Encryption Key (CEK) from a producer to a recipient.

Key sharing mechanisms are exposed as their own plugin system, only accepted by JWE plugins. 

Key sharing plugins can be freely mixed with encryption plugins, as most of them are agnostic to the encryption algorithm used. There are a few exceptions to this rule, which are highlighted in this documentation. If a key sharing plugin happens to be mixed with an incompatible encryption plugin, `jwt.ErrConflictingHeader` is returned.

Available algorithms:
- [Direct Key Encryption](https://github.com/a-novel-kit/jwt/wiki/Direct-Key-Encryption-(JWE))
- [Key Wrapping](https://github.com/a-novel-kit/jwt/wiki/Key-Wrapping-(JWE))
- [Key Encryption](https://github.com/a-novel-kit/jwt/wiki/Key-Encryption-(JWE))
- [Key Derivation](https://github.com/a-novel-kit/jwt/wiki/Key-Derivation)