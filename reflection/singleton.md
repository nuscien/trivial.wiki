# Singleton and renew

A way to manage the singleton instance.

In `Trivial.Reflection` namespace of `Trivial.dll` [library](./core).

## Singleton keeper

You can create a singleton keeper with the way to get the instance and automatically renew as need.

```csharp
class SampleSingletonKeeper : SingletonKeeper<int>
{
    public SampleSingletonKeeper() : base()
    {
    }

    public TimeSpan Expiration { get; set; } = TimeSpan.FromSeconds(1);

    protected override Task<bool> NeedRenewAsync()
    {
        return Task.FromResult(DateTime.Now - RefreshDate > Expiration);
    }

    protected override async Task<T> ResolveFromSourceAsync()
    {
        return Cache + 1;
    }
}
```

Then you can get the instance anywhere. The renew operation is thread-safe and will occur automatically as need when it expires.

```csharp
var instance = new SampleSingletonKeeper();
var i = await instance.GetAsync();
```

## Singleton renew scheduler

Since `SingletonKeeper` will auto renew the instance when you call `GetAsync` member method and it expires, you may want to ask the it renew in schedule.

```csharp
// The singleton keeper will renew in every 2s.
var scheduler = new SingletonRenewScheduler<int>(instance, TimeSpan.FromSeconds(2), TimeSpan.FromSeconds(2)))

// Dispose the scheduler when you do not want it runs any more.
scheduler.Dispose();
```
