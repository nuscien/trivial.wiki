# OAuth

OAuth 2.0 supports.

In `Trivial.Security` namespace of `Trivial.dll` [library](./core).

## Authentication

You can use following additional models for OAuth and app key.

- `TokenInfo` The access token and other properties.
- `AppAccessingKey` The app identifier and secret key.

You can access the resources required access token authentication by using an instance of the `OAuthClient` class with the `AppAccessingKey` instance, scope and authorization URI. Following is an example for WNS.

```csharp
// Inialize a new instance of OAuth client
// with client identifier, client secret, authorization URI and scope.
var oauth = new OAuthClient(
    "client_id",        // Client ID.
    "client_secret",    // Client secret.
    new Uri("https://login.live.com/accesstoken.srf"),
    "notify.windows.com");

// Get access token.
await oauth.ResolveTokenAsync(new ClientTokenRequestBody());

// Then you can create the JSON HTTP web client when you need,
// And it will set the access token into the authorization header.
var httpClient = oauth.Create<ResponseBody>();

// And, of course, you can get the access token by following property.
var token = oauth.Token;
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
