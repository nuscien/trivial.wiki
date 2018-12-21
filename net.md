# Network

Provides network utilities.

In `Trivial.Net` namespace of `Trivial.dll` [library](./core).

## HTTP client

Now you can write to a specific file or serialize as a specific type directly from a `System.Net.Http.HttpContent` by following extension method now.

- `WriteFileAsync` Write to a specific file with progress report supports.
- `SerializeJsonAsync` Serialize as a specific type by JSON.
- `SerializeXmlAsync` Serialize as a specific type by XML.
- `SerializeAsync` Serialize as a specific type by a given serializer.

## HTTP URI

You can create an HTTP URI instance by `HttpUri` to set the properties and convert from/to URI object.

```csharp
var url = "https://dotnet.microsoft.com/learn?q=abcd&from=#welcome";
var httpUri = HttpUri.Parse(url);

// httpUri.IsSecure == true
// httpUri.Host == "dotnet.microsoft.com"
// httpUri.Query.ToString() == "q=abcd&from="
// httpUri.Path == "/learn"
// httpUri.Hash == "#welcome"

// httpUri.ToString() == url
// ((Uri)httpUri).ToString() == url
// (HttpUri)(new Uri(url)) == httpUri
```
