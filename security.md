# Security & Authentication

Provides some helper functions and extension functions for symmetric algorithm, hash algorithm and `System.Security.SecureString`. And contains some models and client for OAuth.

In `Trivial.Security` namespace of `Trivial.dll` [library](./core).

## RSA

You can parse a PEM string (OpenSSL RSA key) or an XML string to the `RSAParameters` class.

```csharp
var parameters = RSAUtility.Parse(pem);
```

And you can convert back by using the extension function `ToPrivatePEMString` or `ToPublicPEMString`. And also you can use the extension function `ToXElement` to export the XML.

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

You can use hash a string and validate it.

```csharp
var original = "The string to hash";
var sha256 = HashUtilities.ComputeHashString(SHA256.Create, original);
var isVerified = HashUtilities.Verify(SHA256.Create, original, sha256); // --> true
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

## Token exchange based on RSA

You can save the access token locally and send it to server after encryption by the public key from the other side. And send a public key registered in current container to the other side so that it can use the same mechanism to transfer the token encrypted back and you can decrypt it by your private key.

Class `RsaTokenExchange` will help you to do so in both sides.

```csharp
// Create a token exchange instance and create a pair of RSA key.
var token = new RsaTokenExchange();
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
```
