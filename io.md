# I/O

Provides the utilities for file and stream.

In `Trivial.IO` namespace of `Trivial.dll` [library](./core).

## File and directory

Provide the helper functions and extension functions for file and directory.

### Directory copy

You can copy a directory by following way.

```csharp
var folder = new DirectoryInfo(@"C:\Temp");
var newFolder = await folder.CopyToAsync("C:\Temp2");
```

### Special path

You can get the path which is in a special folder.

```csharp
var msoDir = FileExtension.GetLocalDir(@"%ProgramFiles%\Microsoft Office");
var explorerFile = FileExtension.GetLocalFile(@"%windir%\explorer.exe");
```

### File size string

You can get a string for the file size.

```csharp
var size = FileExtension.FileSize(12345); // 12.1KB
```

## Stream

You can copy a stream to another one with progress reporting supports.

```csharp
using (var a = new FileStream("a.png", FileMode.Open))
{
    var size = a.Length;
    using (var b = new FileStream("b.png", FileMode.Create))
    {
        var progress = new Progress<long>(bytesCopied =>
        {
            Console.WriteLine("{0:F2}%", bytesCopied * 100.0 / size);
        });
        await a.CopyToAsync(b, progress);
    }
}
```
