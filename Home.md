# Contents

* [Lists Extensions](#Lists-Extensions)
  * [Base IEnum/IDict](#Base-IEnumIDict)
  * [Integer Extensions](#Integer-Extensions)
  * [Boolean Extensions](#Boolean-Extensions)
  * [String Extensions](#String-Extensions)
* [Integers](#Integers)
* [Strings](#Strings)

# Lists Extensions

> Note: All random operations can be controlled with `EnumerableExtensions.Random` property.

```C#
var list1 = new List<string>()
{
    "A", "B", "C", "D",
};

Console.WriteLine(list1.Shuffle().JoinString());
>>> C, A, D, B
Console.WriteLine(list1.Shuffle().JoinString());
>>> C, B, D, A

EnumerableExtensions.Random = new Random(42);
Console.WriteLine(list1.Shuffle().JoinString());
>>> C, A, B, D
EnumerableExtensions.Random = new Random(42);
Console.WriteLine(list1.Shuffle().JoinString());
>>> C, A, B, D
```

## Base IEnum/IDict

* JoinString
* Shuffle
* SequenceEquality
* DictionaryEquality

### JoinString
```C#
var list = new List<string>()
{
    "A", "B", "C", "AB", "CB"
};
Console.WriteLine(list.JoinString());

>>> A, B, C, AB, CB
```

### Shuffle
```C#
var list = new List<string>()
{
    "A", "B", "C", "AB", "CB"
};
Console.WriteLine(list.Shuffle().JoinString());

>>> A, AB, C, CB, B
```

### SequenceEquality
```C#
var list1 = new List<string>()
{
    "A", "B", "C", "D",
};
var list2 = new List<string>()
{
    "A", "C", "D", "B",
};
var list3 = new List<string>()
{
    "A", "B", "C",
};

// System.Linq IEnumerable.SequenceEqual() - Order Sensitive
Console.WriteLine(list1.SequenceEqual(list2));
>>> False

// SKiLs.Utils.Extensions IEnumerable.DictionaryEquality() - Order Insensitive
Console.WriteLine(list1.SequenceEquality(list2));
>>> True

Console.WriteLine(list1.SequenceEqual(list3));
>>> False
Console.WriteLine(list1.SequenceEquality(list3));
>>> False
```

### DictionaryEquality
```C#
var list1 = new Dictionary<string, int>()
{
    { "A", 0 },
    { "B", 0 },
    { "C", 0 },
};
var list2 = new Dictionary<string, int>()
{
    { "A", 0 },
    { "C", 0 },
    { "B", 0 },
};
var list3 = new Dictionary<string, int>()
{
    { "A", 0 },
    { "B", 3 },
    { "C", 0 },
};
var list4 = new Dictionary<string, int>()
{
    { "A", 0 },
    { "B", 0 },
    { "D", 0 },
};

// System.Linq IEnumerable.SequenceEqual() - Order Sensitive
Console.WriteLine(list1.SequenceEqual(list2));
>>> False

// SKiLs.Utils.Extensions IDictionary.DictionaryEquality() - Order Insensitive
Console.WriteLine(list1.DictionaryEquality(list2));
>>> True

Console.WriteLine(list1.SequenceEqual(list3));
>>> False
Console.WriteLine(list1.DictionaryEquality(list3));
>>> False
Console.WriteLine(list1.SequenceEqual(list4));
>>> False
Console.WriteLine(list1.DictionaryEquality(list4));
>>> False
```

[Back to contents](#Contents)

## Integer Extensions

[Back to contents](#Contents)

## Boolean Extensions

[Back to contents](#Contents)

## String Extensions

[Back to contents](#Contents)


# Integers

[Back to contents](#Contents)

# Strings

[Back to contents](#Contents)