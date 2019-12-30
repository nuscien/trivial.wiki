# JSON

Includes writable JSON DOM and lots of commonly used JSON converters.

In `Trivial.Text` [namespace](./text) of `Trivial.dll` [library](./core). For version 3.0 and above only.

## JSON DOM

You can create a writable JSON DOM including JSON object `JsonObject` and JSON array `JsonArray`.

```csharp
var json = new JsonObject
{
    { "prop-a", 1234 },
    { "prop-b", "opq" },
    { "prop-c", true },
    { "prop-d", new JsonArray { 5678, "rst" } }
};
```

And you can write to an instance of `System.Text.Json.Utf8JsonWriter` by `WriteTo` member method or get the JSON format string by `ToString` member method.

## JSON converters

Includes a lot of useful JSON converters so that you can use `System.Text.Json.Serialization.JsonConvertAttribute` attribute to use for member properties of the model.

| Converters | .NET types | JSON value type |
| ----------------- | ---------- | ---------- |
| `JsonJavaScriptTicksConverter`, and its nullable value conveters and fallback converters | `DateTime` or `DateTime?` | JavaScript ticks number |
| `JsonUnixTimestampConverter`, and its nullable value conveters and fallback converters | `DateTime` or `DateTime?` | Unix timestamp number |
| `JsonNumberConverter` and `JsonNumberConverter.NumberStringConverter` | `Int32` or other number type | `number` or `string` |
| `JsonStringListConverter` and its character separated converters (such as `JsonStringListConverter.WhiteSpaceSeparatedConverter`) | class of IEnumerable<string> | `string` or `string[]` |
| `JsonObjectConverter` | `JsonObject` or `JsonArray` | `object` or `array` |

For example.

```csharp
public class Model
{
    [JsonConverter(typeof(JsonNumberConverter))
    public int Number { get; set; }

    [JsonPropertyName("creation")]
    [JsonConverter(typeof(JsonJavaScriptTicksConverter))
    public DateTime CreationTime { get; set; }

    [JsonConverter(typeof(JsonObjectConverter)]
    public JsonObject Properties { get; set; }
}
```

Now you can deserialize following JSON.

```json
{
    "number": "1234",
    "creation": 1577628663614,
    "properties": {
        "items": [ 5, 6, 7, "a", "b", "c" ]
        "bool": true
    }
}
```