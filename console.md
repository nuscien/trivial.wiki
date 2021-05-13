# Trivial.Console

[![NuGet package](https://img.shields.io/nuget/dt/Trivial.Console)](https://www.nuget.org/packages/Trivial.Console)
[![MIT licensed](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/nuscien/trivial/blob/master/LICENSE)

The useful utilities for console application. You can use the library free for your console application to parse the arguments, dispatch verbs, etc. It also contains some rich user interface console controls, such as selection, for you use.

## Import

This library targets .NET 6, .NET 5, .NET Core 3.1, .NET Framework 4.8 and .NET Standard 2.0.

You can install the package from [NuGet](https://www.nuget.org/packages/Trivial.Console) to your project by following way.

```sh
PM > Install-Package Trivial.Console
```

Or you can also clone the repository to build and add as a reference to your project.

## Namespace

Then add following namespace to your code file to use.

```csharp
using Trivial.Console;
```

# Features

- [Arguments](./console-arguments) An instance provided a way to access values from the arguments and dispatch the command verbs.
- [Line](./console-line) You can write a temporary line to the standard output stream and update it later when need before the line terminator.
- [Selection](./console-selection) You can write a selection to the standard output stream so that use can use arrow key and other keys to select the item.
- [Progress](./console-progress) You can write a progress bar to the standard output stream to show a status value update.
