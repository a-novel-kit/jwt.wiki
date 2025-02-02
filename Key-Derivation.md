Key derivation uses a mathematical property of ECDH keys: given 2 private/public key pair, the same key can be retrieved using a party private key, and the other party public key.

On the producer side:

```
producerCEK := Derive(ProducerPrivateKey, RecipientPublicKey)
```

On the recipient side:

```
recipientCEK := Derive(RecipientPrivateKey, ProducerPublicKey)
```

If the proper keys are used, `producerCEK` and `recipientCEK` will be equal.