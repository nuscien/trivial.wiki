# Security & Authentication

Provides some helper functions and extension functions for symmetric algorithm, hash algorithm and `System.Security.SecureString`. And contains some models and client for OAuth.

In `Trivial.Security` namespace of `Trivial.dll` [library](./core).

## RSA

You can parse a PEM string (OpenSSL RSA key) or an XML format string to the `RSAParameters` class.

```csharp
var parameters = RSAUtility.Parse(pem);
```

And you can convert back by using the extension function `ToPrivatePEMString` or `ToPublicPEMString`. And also you can use the extension function `ToXElement` or `ToXmlDocument` to export as XML.

## Symmetric

You can encrypt a secret string or decrypt a cipher string by symmetric algorithm as following.

```csharp
// Encryption Key and IV.
var key = ...;
var iv = ...;

// AES sample.
var original = "Original secret string";
var cipher = SymmetricUtilities.Encrypt(Aes.Create, original, key, iv);
var back = SymmetricUtilities.Decrypt(Aes.Create, cipher, key, iv); // back == original
```

### Hash

You can hash a string and validate it.

```csharp
var original = "The string to hash";

// SHA-256
var sha256Hash = HashUtilities.ToHashString(SHA256.Create, original);
var isVerified = HashUtilities.Verify(SHA256.Create, original, sha256Hash); // --> true

// SHA-3-512
var sha3512Name = new HashAlgorithmName("SHA3512");
var sha3512Hash = HashUtilities.ToHashString(sha3512Name, original);
var isVerified3512 = HashUtilities.Verify(sha3512Name, original, sha3512Hash); // --> true
```

## Secure string

Now you can convert or append a string to a secure string easily.

```csharp
var plain = "Hello";
var secureStr = plain.ToSecure();
secureStr.AppendString(" world!");
```

And if you use a `SecureString` to store the password, and you will get a helper to set new password with old checking now.

```csharp
var password = "123456".ToSecure();

// You need pass the arguments with the new password,
// optional old password and optional confirm new password.
password.Set("654321", "123456", "654321");

// Convert to plain string.
password.ToUnsecureString(); // --> 654321
```

## Authentication

You can use following additional models for OAuth and app key.

- `TokenInfo` The access token and other properties.
- `AppAccessingKey` The app identifier and secret key.

You can also implement the `OpenIdTokenClient` abstract class for OAuth client to following scenarios.

- Validate a code and get its access token.
- Refresh the access token.

For the 3rd party token resolver, you can just implement abstract class `TokenResolver`, and get its access token by calling its `GetAsync()` member method. Following is a sample for Windows Push Notification Service.

```csharp
public class WnsTokenResolver : TokenResolver
{
    private const string LOGIN_URL = "https://login.live.com/accesstoken.srf";

    public TokenResolver(AppAccessingKey appKey): base(appKey)
    {
    }

    public TokenResolver(string appId, string appSecretKey): base(appId, appSecretKey)
    {
    }

    public TokenResolver(string appId, SecureString appSecretKey): base(appId, appSecretKey)
    {
    }

    // Implement the method to create the HTTP request message to send for resolving the access token.
    protected override HttpRequestMessage CreateResolveMessage(SecureString appSecretKey)
    {
        return new HttpRequestMessage(HttpMethod.Post, LOGIN_URL)
        {
            Content = new StringContent(
                $"grant_type=client_credentials&client_id={HttpUtility.UrlEncode(AppId)}&client_secret={HttpUtility.UrlEncode(appSecretKey.ToUnsecureString())}&scope=notify.windows.com",
                Encoding.UTF8,
                "application/x-www-form-urlencoded")
        };
    }
}
```

## JWT

You can create a JSON web token to get the string encoded by initializing a new instance of the `JsonWebToken` class.

```csharp
var sign = HashSignatureProvider.CreateHS512("a secret string");
var jwt = new JsonWebToken<Model>(new Model(), sign);
var jwtStr = jwt.ToEncodedString();

// Get authenticiation header value.
var header = jwt.ToAuthenticationHeaderValue();

// Parse.
var jwtSame = JsonWebToken<Model>.Parse(jwtStr, sign); // jwtSame.ToEncodedString() == jwtStr
```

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

So you can use this in both 2 sides. Following is an example of flow, suppose one is server side and another is client side.

1. Client side asks for a server encrypt key to encrypt the authorization form filled in client.
2. Server side sends a server encrypt key and its identifier. This key is a public key (marked as S-Key-Public here) for encryption. Its private key (marked as S-Key-Private here) is used to decrypt. Both keys and its identifier (marked as S-Key-Id here) should cache in server.
3. Client creates a pair of private key and public key. The private key (marked as C-Key-Private here) is used to decrypt data and the public key (marked as C-Key-Public here) is used to encrypt. The key pair should cache in client with an identifier (marked as C-Key-Id here).
4. Client uses S-Key-Public to encrypt the form now and send it back to server with the S-Key-Id, C-Key-Public and C-Key-Id. Client also need cache S-Key-Id and S-Key-Public in local.
5. Server uses S-Key-Id to find the S-Key-Private to decrypt the form. Then generates a token and encrypt it by C-Key-Public. Then send the token encrypted back to client with C-Key-Id. Server also need cache C-Key-Id and C-Key-Public with a mapping relationship with the token.
6. Client uses C-Key-Id to find C-Key-Private to decrypt the token. At next time, client sends the data and the token encrypted by S-Key-Public with S-Key-Id.
7. Server uses S-Key-Id to find the S-Key-Private to decrypt the token to authorize. Then process the business logic of request. Then return the result and the token encrypted by C-Key-Public with C-Key-Id.

Here, in server side, C-Key-Public is the `EncryptKey`, C-Key-Id is the `EncryptKeyId`, S-Key-Public is the `PublicKey` and S-Key-Id is the `Id`; in client side, C-Key-Public is the `PublicKey`, C-Key-Id is the `Id`, S-Key-Public is the `EncryptKey` and S-Key-Id is the `EncryptKeyId`; in both, token is in `AccessToken`, the private key is not accessable directly.
