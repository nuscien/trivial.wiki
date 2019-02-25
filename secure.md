# Secure

Provides some helper functions and extension functions for symmetric algorithm, hash algorithm and `System.Secure.SecureString`. And contains some models for OAuth.

In `Trivial.Tasks` namespace of `Trivial.dll` [library](./core).

## Encrypt and hash

You can encrypt a secret string or decrypt a cipher string by symmetric algorithm as following.

```csharp
// Encryption Key and IV.
var key = ...;
var iv = ...;

// AES sample.
var original = "Original secret string";
var cipher = SymmetricExtension.Encrypt(Aes.Create, original, key, iv);
var back = SymmetricExtension.Decrypt(Aes.Create, cipher, key, iv); // back == original
```

And the hash sample is here.

```csharp
var original = "The string to hash";
var sha256 = HashExtension.ComputeHashString(SHA256.Create, original);
var isVerified = HashExtension.Verify(SHA256.Create, original, sha256); // true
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

And you can also implement the `OpenIdTokenClient` abstract class for OAuth client.

For 3rd party token resolver, you can just implement abstract class `TokenResolver` for maintain the token by calling its `GetAsync()` member method. Following is a sample for Windows Push Notification Service.

```csharp
public class WnsTokenResolver : TokenResolver
{
    public TokenResolver(AppAccessingKey appKey): base(appKey)
    {
    }

    // Implement the method to fill properties in the web client instance.
    protected override void PrepareWebClient(JsonHttpClient<TokenInfo> webClient, AppAccessingKey appInfo)
    {
        if (webClient.Uri != null) return;
        webClient.Method = HttpMethod.Post;
        webClient.Uri = new Uri("https://login.live.com/accesstoken.srf");
        webClient.Headers.Add("Content-Type", "application/x-www-form-urlencoded");
        webClient.RequestContent = new StringContent(string.Format(
            "grant_type=client_credentials&client_id={0}&client_secret={1}&scope=notify.windows.com",
            HttpUtility.UrlEncode(appInfo.Id),
            HttpUtility.UrlEncode(appInfo.Key.ToString())));
    }
}
```
