# JSON

CSV accessing.

In `Trivial.Text` namespace of `Trivial.dll` [library](./core).

> Version 3.0 and above only.

## JSON DOM

You can create a writable JSON DOM including JSON object `JsonObject` and JSON array `JsonArray`.

```csharp
var json = new JsonObject();
json.SetValue("prop-a", 1234);
json.SetValue("prop-b", "opq");

var arr = new JsonArray();
json.Add(5678);
json.Add("rst")
```

And you can write to an instance of `System.Text.Json.Utf8JsonWriter` by `WriteTo` member method or get the JSON format string by `ToString` member method.

## JSON converters

Includes a lot of useful JSON converters so that you can use `System.Text.Json.Serialization.JsonConvertAttribute` attribute to use for member properties of the model.

- `JsonJavaScriptTicksConverter` and `JsonUnixTimestampConverter`, and their nullable value conveters and fallback converters.
- `JsonNumberStringConverter`.
- `JsonStringListConverter` and `JsonStringListConverter.WhiteSpaceSeparatedConverter`.
- `JsonObjectConverter`.

