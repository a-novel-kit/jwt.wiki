Plugins are only interfaces, so you are free to bring your own logic for generating JWTs. This is a step-by-step guide on how to build a plugin tailored to your needs.

# Preamble

If you write your own plugin, you MUST be aware of the following:

- **Deviation from the standards**: a good understanding of both [JSON Web Algorithms](https://datatracker.ietf.org/doc/html/rfc7518) and [JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519) is recommended. If you introduce deviations from the standards, then they MUST be understood by any application consumming your tokens.

# Understanding the Token interface

You may remember those last lines from the initial producer example:

```go
token, _ := producer.Issue(context.Background(), claims, nil)

// eyJhbGciOiJub25lIn0.eyJmb28iOiJiYXIifQ
fmt.Println(token.String())
```

The value returned by a producer is not a string token, but a special `Token` interface. This interface is very important, as it allows plugins to return values with vastly different shapes.

## Understanding the Compact JWT Representation

JWT defines 2 representations: a plain JSON format (not supported currently in this package), and a compact base64 format. The compact format consists of plain strings, separated by dots. This is highlighted by the most basic JWT format (unsigned token with `{"alg":"none"}` as a header).

```
[HEADER].[PAYLOAD]
```

However, most tokens implement extra steps, and information about those steps are transmitted as whole new token members. Take both the JWS and JWE tokens:

*JWS*
```
[HEADER].[PAYLOAD].[SIGNATURE]
```

*JWE*
```
[HEADER].[ENCYRPTED_KEY].[INITIALIZATION_VECTOR].[CIPHERTEXT].[AUTHENTICATION_TAG]
```

Those representations differ vastly, as the JWT specification lets every algorithm decide how they put together the token at the end. The only standard part is the header, always coming first.