# Security

Provides some helper functions and extension functions for symmetric algorithm, hash algorithm and `System.Security.SecureString`. And contains some models and client for OAuth.

In `Trivial.Security` namespace of `Trivial.dll` [library](./core).

## Encrypt and hash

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

And the hash sample is here.

```csharp
var original = "The string to hash";
var sha256 = HashUtilities.ComputeHashString(SHA256.Create, original);
var isVerified = HashUtilities.Verify(SHA256.Create, original, sha256); // true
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
    private readonly Uri loginUri = new Uri("https://login.live.com/accesstoken.srf");

    public TokenResolver(AppAccessingKey appKey): base(appKey)
    {
    }

    public TokenResolver(string appId, string appSecretKey): base(appId, appSecretKey)
    {
    }

    public TokenResolver(string appId, SecureString appSecretKey): base(appId, appSecretKey)
    {
    }

    // Get the URI for resolving the access token.
    protected override Uri GetResolveUri(SecureString appSecretKey)
    {
        return loginUri;
    }

    // Implement the method to fill properties in the web client instance.
    protected override JsonHttpClient<TokenInfo> CreateWebClient(SecureString appSecretKey)
    {
        var webClient = base.CreateWebClient(appSecretKey);
        if (webClient.Uri != null) return webClient;
        webClient.Method = HttpMethod.Post;
        webClient.RequestContent = new StringContent(
            $"grant_type=client_credentials&client_id={HttpUtility.UrlEncode(AppId)}&client_secret={HttpUtility.UrlEncode(appSecretKey.ToUnsecureString())}&scope=notify.windows.com",
            Encoding.UTF8,
            "application/x-www-form-urlencoded");
        return webClient;
    }
}
```
