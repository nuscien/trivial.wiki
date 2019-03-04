# Maths

This library contains a lot of models for mathematics, numbers and spatial. It also contains some arithmetic functions. And symbols and numbers.

In `Trivial.Maths` namespace of `Trivial.dll` [library](./core).

## Arithemtic

You may use `System.Math` class for most scenarios you will use mathematics. The class `Arithemtic` is a supplementary. For example, you can test if a number is a prime and get further prime number by following way.

```csharp
// Test whether a specific integer is a prime number.
var isPrime1 = Arithemtic.IsPrime(256); // false
var isPrime2 = Arithemtic.IsPrime(257); // true
var isPrime3 = await Arithemtic.IsPrimeAsync(2305843009213693951); // true

// Get the prime number after the given number.
var nextPrime = Arithemtic.NextPrimeAsync(524287); // 524341

// Get the prime number before the given number.
var prevPrime = Arithemtic.NextPrimeAsync(524287); // 524269
```

And you can also calculate the factorial for a specific integer.

```csharp
var a = Arithmetic.Factorial(20); // 2432902008176640000
var b = Arithmetic.FactorialApproximate(100); // 9.33262154439442e+157
```

The greatest common divisor and the least common multiple.

```csharp
var c = Arithmetic.Gcd(192, 128); // 64
var d = Arithmetic.Lcm(192, 128); // 384
```

## Numbers

You can get some number symbols in string by the constants fields of the `NumberSymbols` class and the `BooleanSymbols` class. And You can get the Roman number in `RomanNumber.Uppercase` static property (and `RomanNumber.Lowercase` for lowercase).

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

And for Chinese and Japanese.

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

## Angle and polar point

- `Angle` Angle.
- `PolarPoint` The point in polar coordinates.

## Set

- `NullableValueSimpleInterval<T>` & `StructValueSimpleInterval<T>` Interval, e.g. `new StructValueSimpleInterval<int>(20, 100, false, true)` means `[20, 100)`.

## Rectangular coordinates

- `OneDimensionalPoint` The point in 1D (line) coordinates.
- `TwoDimensionalPoint` The point in 2D (flat) coordinates.
- `ThreeDimensionalPoint` The point in 3D (stereoscophic) coordinates.
- `FourDimensionalPoint` The point in 4D (spacetime) coordinates.
