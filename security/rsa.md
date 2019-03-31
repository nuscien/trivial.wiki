# RSA

RSA utility and related models.

In `Trivial.Security` namespace of `Trivial.dll` [library](./core).

## RSA parameters utility

You can parse a PEM string (OpenSSL RSA key) or an XML format string to the `RSAParameters` class.

```csharp
var parameters = RSAUtility.Parse(pem);
```

And you can convert back by using the extension function `ToPrivatePEMString` or `ToPublicPEMString`. And also you can use the extension function `ToXElement` or `ToXmlDocument` to export as XML.

## Token exchange based on RSA

You can save the access token locally and send it to server after encryption by the public key from the other side. And send a public key registered in current container to the other side so that it can use the same mechanism to transfer the token encrypted back and you can decrypt it by your private key.

Class `RSATokenExchange` will help you to do so in both sides.

```csharp
// Create a token exchange instance and create a pair of RSA key.
var token = new RSATokenExchange();
token.CreateCrypto();

// Get the public key to send to the other side
// so that they can use this to encrypt the access token
// and send back to us.
var publicKey = token.PublicKey.ToPublicPEMString();

// Save the access token from the other side.
// The access token is encrypted by the current public key
// and we can decrypt by the private key stored in this instance to save.
token.DecryptToken(tokenReceived);

// Save the other side public key.
var otherSidePublicKey = ...; // An RSA public key from the other side.
token.EncryptKey = RSAUtility.Parse(otherSidePublicKey);

// Get the Base64 of the token encrypted by the other side public key.
var tokenToSend = token.EncryptToken();

// Get the authentication header value in JSON web token format
// using HMAC SHA-512 keyed hash algorithm to signature for example.
var sign = HashSignatureProvider.CreateHS512("a secret string");
var jwt = token.ToJsonWebTokenAuthenticationHeaderValue(sign);
```

So you can use this in both 2 sides.
