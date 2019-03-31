# Cache

Data cache.

In `Trivial.Data` namespace of `Trivial.dll` [library](./core).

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
