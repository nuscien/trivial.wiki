# Trivial.Console


[![NuGet package](https://img.shields.io/nuget/dt/Trivial.Console)](https://www.nuget.org/packages/Trivial.Console)

The useful utilities for console application. You can use the library free for your console application to parse the arguments, write the selection, dispatch verbs, etc.

## Import

This library is based on .NET Core 3.1 (v2 is based on .NET Standard 2.0).

You can install the package from [NuGet](https://www.nuget.org/packages/Trivial.Console) to your project by following way.

```sh
PM > Install-Package Trivial.Console
```

Or you can also clone the repository to build and add the reference to your project.

## Namespace

Then add following namespace to your code file to use.

```csharp
using Trivial.Console;
```

# Features

- [Arguments](./console-arguments) An instance provided a way to access values from the arguments.
- [Line](./console-line) You can write a temporary line to the standard output stream and write another to replace it.
- [Selection](./console-selection) You can write a selection to the standard output stream so that use can use arrow key and other keys to select the item.
