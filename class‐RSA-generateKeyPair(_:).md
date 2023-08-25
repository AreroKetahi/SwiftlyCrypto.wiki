# generateKeyPair(_:)

Generate a key pair

```swift
func generateKeyPair(_ keySize: Int = 4096) throws -> (RSAPrivateKey, RSAPublicKey)
```

## Parameters

### keySize

Key size, default as `4096`

## Return Value

private key and public key (in order)