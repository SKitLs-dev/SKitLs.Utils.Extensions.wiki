_Wiki package version: 0.2.x_

_Review Date: 26.10.2024_

# Contents

* [Lists Extensions](#Lists-Extensions)
  * [Base IEnum/IDict](#Base-IEnumIDict)
  * [Random IEnum](#Random-IEnum-Extensions)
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

_[Back to contents](#Contents)_

## Base IEnum/IDict

* JoinString
* Shuffle
* SequenceEquality
* DictionaryEquality

### JoinString
Concatenates all the values in the specified collection, using the specified separator between each string.

_Yep, similar to `string.Join`, but shorter._

```C#
var list = new List<string>()
{
    "A", "B", "C", "AB", "CB"
};
Console.WriteLine(list.JoinString());

>>> A, B, C, AB, CB
```

### Shuffle
Shuffles the elements of the specified collection.

```C#
var list = new List<string>()
{
    "A", "B", "C", "AB", "CB"
};
Console.WriteLine(list.Shuffle().JoinString());

>>> A, AB, C, CB, B
```

### SequenceEquality
Determines whether two collections are equal by comparing their elements. Order insensitive.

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
Determines whether two dictionaries are equal by comparing their keys and values. Order insensitive.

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

_[Back to contents](#Contents)_


## Random IEnum Extensions

* Take Random
* Select Sample

### Random Value
Selects a random element from a collection. This method is an extension of IEnumerable and returns one random item.
```C#
var items = new List<int> { 1, 2, 3, 4, 5 };
Console.WriteLine(items.Random());
>>> Outputs a random item, e.g., "3"
```

### Select Sample
Generates a specified number of random items from a collection. This method randomly shuffles the collection and takes the desired count.
```C#
var items = new List<int> { 1, 2, 3, 4, 5 };
Console.WriteLine(items.Sample(3).JoinString());
>>> Outputs 3 random items, e.g., "2, 4, 1"
```

_[Back to contents](#Contents)_


## Integer Extensions

* ShiftValues
* FirstAvailableValue

### ShiftValues
Shifts each number in the list by a specified amount.
```C#
var samples = 7;
Console.WriteLine(samples.ToRange().ShiftValues(10).JoinString());
>>> 10, 11, 12, 13, 14, 15, 16
Console.WriteLine(samples.ToRange(0).ShiftValues(10).JoinString());
>>> 10, 10, 10, 10, 10, 10, 10
```

### FirstAvailableValue
Finds the first available integer value that is greater than a specified minimum value and not present in the list.

```C#
var database_ids = new List<long>() { 1, 2, 4, 5, 6 };
Console.WriteLine(database_ids.FirstAvailableValue(0));
>>> 0
Console.WriteLine(database_ids.FirstAvailableValue(1));
>>> 3
```

_[Back to contents](#Contents)_

## Boolean Extensions

* AllTrue()
* AllFalse()
* AnyTrue()
* AnyFalse()

### AllTrue()
Determines whether elements in the sequence are true.

```C#
var list = new List<long>() { 1, 2, 3, 4, 5, 6 };
Console.WriteLine(list.Select(x => x % 2 == 0).AllTrue());
>>> False
```

### AllFalse()
Determines whether elements in the sequence are false.

```C#
var list = new List<long>() { 1, 2, 3, 4, 5, 6 };
Console.WriteLine(list.Select(x => x % 2 == 0).AllFalse());
>>> False
```

### AnyTrue()
Determines whether any element in the sequence is true.

```C#
var list = new List<long>() { 1, 2, 3, 4, 5, 6 };
Console.WriteLine(list.Select(x => x % 2 == 0).AnyTrue());
>>> True
```

### AnyFalse()
Determines whether any element in the sequence is false.

```C#
var list = new List<long>() { 1, 2, 3, 4, 5, 6 };
Console.WriteLine(list.Select(x => x % 2 == 0).AnyFalse());
>>> True
```

_[Back to contents](#Contents)_

## String Extensions

* TrimAll
* JoinAll

### TrimAll
Trims whitespace from each string in the specified collection.

_[Back to contents](#Contents)_

### JoinAll
Joins all elements of a collection of strings into a single string, with each element separated by the specified separator.

_[Back to contents](#Contents)_

# Integers

* ToRange()

## ToRange
Generates a list of integers in a specified range.

```C#
var samples = 7;
Console.WriteLine(samples.ToRange().JoinString());
>>> 0, 1, 2, 3, 4, 5, 6
Console.WriteLine(samples.ToRange(0).JoinString());
>>> 0, 0, 0, 0, 0, 0, 0
```

_[Back to contents](#Contents)_

# Strings

* Multiply

## Multiply
Repeats the specified string a given number of times.

```C#
var data = "Go";
Console.WriteLine(data.Multiply(3));
>>> GoGoGo
```

_[Back to contents](#Contents)_