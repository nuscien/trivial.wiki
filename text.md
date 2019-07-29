# Text

In `Trivial.Text` namespace of `Trivial.dll` [library](./core).

- [CSV](./csv)

# String utilities

Provides some helper functions and extension functions for text.

## String case

You can convert a string to a specific case.

- Uppercase.
- Lowercase.
- Uppercase only for the first letter.
- Lowercase only for the first letter.

```csharp
var a = " how are you?".ToSpecificCase(Cases.FirstLetterUpper);
// a -> " How are you?"
```
