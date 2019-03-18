# Data

This library contains lots of data readers, parsers and utilities.

In `Trivial.Data` namespace of `Trivial.dll` [library](./core).

## CSV

You can parse a CSV text by following way.

```csharp
var csv = new CsvParser("ab,cd,efg\nhijk,l,mn");
foreach (var item in csv)
{
    Console.WriteLine("{0}    {1}    {2}", item[0], item[1], item[2]);
}
// Output:
// ab    cd    efg
// hijk    l    mn
```

If you have a model like following.

```csharp
class Model
{
    public string FieldText { get; set; }
    public int FieldNumber { get; set; }
}
```

Now you can map to the CSV file.

```csharp
var csv = new CsvParser("abcdefg,123\n\"hijk,lmn\", 456");
foreach (var model in csv.ConvertTo<Model>(new[] { "FieldText", "FieldNumber" }))
{
    Console.WriteLine("{0}    {1}", model.FieldText, model.FieldNumber);
}
// Output:
// abcdefg    123
// hijk,lmn    456
```

And you can also send this instance into `StringTableDataReader` construct with field names to load it as a `DbDataReader` object.

## Data cache collection

You can create a collection to cache data with expiration and count limitation by following way.

```csharp
var cache = new DataCacheCollection<Model>
{
    MaxCount = 1000,
    Expiration = TimeSpan.FromSeconds(100)
};
```

So that you can get the data from the cache if has and or add new one if necessary.

```csharp
if (!cache.TryGet("abcd", out item))
{
    item = new Model();
}
```

## Criteria

You can use criteria models and manage your query. It includes following implementation.

- `PropertyCriteria` single property criteria.
- `CollectionCriteria` a group of property criteria and/or collection criteria with boolean operation.

## List data reader

You can create a DB data reader for a generic list by `ListDataReader<T>`.
