# Web

Provides web utilities.

It is in `Trivial.Web` namespace of `Trivial.dll` [library](./core).

## HTTP client

Now you can write to a specific file or serialize as a specific type directly from a `System.Net.Http.HttpContent` by following extension method now.

- `WriteFile` Write to a specific file with progress report supports.
- `SerializeJsonAsync` Serialize as a specific type by JSON.
- `SerializeXmlAsync` Serialize as a specific type by XML.
- `SerializeAsync` Serialize as a specific type by a given serializer.
