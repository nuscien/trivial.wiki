# Hit task

You can create a task controller to manage when a handler shoud be raised.

It is in `Trivial.Tasks` namespace of `Trivial.dll` [library](./core).

## Debounce

Maybe a handler will be asked to process several times in a short time but you just want to process once at the last time because the previous ones are obsolete, e.g. real-time search. You can use following method to do so.

```csharp
var task = HitTask.Debound(() => {
    // Do something...
}, TimeSpan.FromMilliseconds(200));

// Somewhere to raise.
task.ProcessAsync();
```

## Throttle

A handler to be frozen for a while after it has processed.

```csharp
var task = HitTask.Throttle(() => {
    // Do something...
}, TimeSpan.FromMilliseconds(10000));

// Somewhere to raise.
task.ProcessAsync();
```

## Multiple

A handler to process for the specific times and it will be reset after a while.

```csharp
var task = HitTask.Multiple(() => {
    // Do something...
}, 10, null, TimeSpan.FromMilliseconds(200));

// Somewhere to raise.
task.ProcessAsync();
```

## Times

A handler to process for the specific times only and it will be reset after a while, e.g. double click.


```csharp
var task = HitTask.Times(() => {
    // Do something...
}, 2, 2, TimeSpan.FromMilliseconds(200));

// Somewhere to raise.
task.ProcessAsync();
```

# Retry policy

You can set up a task and a retry policy so that the task will process and retry automatically expected when it fails.

It is in `Trivial.Tasks` namespace of `Trivial.dll` [library](./core).

## Retry policy

```csharp
var linearRetryPolicy = new LinearRetryPolicy(3, TimeSpan.FromSeconds(10));

// Following task will throw an InvalidOperationException but it will retry 3 times with 10s interval.
linearRetryPolicy.ProcessAsync(() =>
{
    throw new InvalidOperationException();
}, typeof(InvalidOperationException));
```
