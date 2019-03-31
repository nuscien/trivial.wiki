# Numbers

The number symbols and strings.

In `Trivial.Maths` namespace of `Trivial.dll` [library](./core).

## Symbols

You can get some number symbols in string by the constants fields of the `NumberSymbols` class and the `BooleanSymbols` class.

## Roman number

You can get the Roman number in `RomanNumber.Uppercase` static property and `RomanNumber.Lowercase` for lowercase.

## English number

For English speakers, you can get the English words for a specific number.

```csharp
// Get the string for a specific number. It should be following.
// twelve thousand three hundred and forty-five point six seven
var num1 = EnglishNumber.Default.ToString(12345.67);

// Get the string of the digit one by one by setting the 2nd arg as true. It should be following.
// one two three four five
var num2 = EnglishNumber.Default.ToString(12345, true);

// Get the string of an approximation for a specific number. It should be following.
// 1.2M
var num3 = EnglishNumber.Default.ToApproximationString(1234567);
```

## Chinese and Japanese number

For Chinese and Japanese, you can get by following way.

- `ChineseNumber.Simplified` Simplified Chinese number.
- `ChineseNumber.SimplifiedUppercase` Simplified Chinese uppercase number.
- `ChineseNumber.Traditional` Traditional Chinese number.
- `ChineseNumber.TraditionalUppercase` Traditional Chinese uppercase number.
- `JapaneseNumber.Default` Japanese number.

```csharp
// Get the string for a specific number. It should be following.
// 一万两千三百四十五点六七
ChineseNumber.Simplified.ToString(12345.67);

// Get the string of the digit one by one by setting the 2nd arg as true. It should be following.
// 一二三四五
ChineseNumber.Simplified.ToString(12345, true);

// Get the uppercase number string. It should be following.
// 壹萬贰仟叄佰肆拾伍
ChineseNumber.SimplifiedUppercase.ToString(12345);


// Get the string of an approximation for a specific number. It should be following.
// 123.5万
var num3 = ChineseNumber.Simplified.ToApproximationString(1234567);
```
