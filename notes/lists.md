```mdextension
Title: lists
```

Overview

A fundamental data structure (a structure that holds data) in Python is the **list**. A list can store heterogeneous elements (elements with different data types).

The syntax is

```python
a = [1, 2, 5]         # Stores all ints
b = [1, 'hello', 2.2] # Stores an int, str, and float
```

Adding a space after a comma is a common convention in Python programs. It is not needed, but you should get in the habit of using this convention. People and code "linters" (grammar and spell checkers for code) will complain otherwise.

To determine how many elements are in a list, use the `len()` function, which returns an integer, e.g.,

```python
len(a) # 3
```

A related data structure is the **tuple**. Think of it as a list that can't be changed. Instead of being specified with square braces, e.g., `a = [1, 2, 3]`, it is specified with parentheses, e.g., `a = (1, 2, 3)`.

# Accessing and Modifying List Elements

## Accessing a Single Element

To access a single element in a list, use the notation `listvar[i]`, where `listvar` is the name of a list variable and `i` is an integer.

Python indices are **zero-based** - the first element's address is `0`.

```python
a = [0, 11, 22]
a[0] # 0 (1st element in a)
a[1] # 11 (2nd element in a)
a[2] # 22 (3rd element in a)
a[3] # Error
len(a) # 3
a[len(a)-1] # 22 (same as a[2])
```

Python allows **index-wrapping** (negative indexing) - The last element has an index of `-1`.  Larger negative numbers correspond to elements near the start of the array.

```python
a = [0, 11, 22]
# Python's view of a
#    [   0    11,    22,    0,    11,  22]
#    a[-3]  a[-2]  a[-1]  a[0]   a[1]  a[2]
```

```python
a = [0, 11, 22]
a[len(a)-1] # 22 (last element in a)
a[-1]       # 22 (more compact reference to last element)

a[len(a)-2] # 11 (second-to-last element in a)
a[-2]       # 11 (more compact reference to second-to-last element)

a[len(a)-4] # Error
a[-4]       # Error
```

## Modifying a Single Element

A list element can be modified in the way that you would expect.

```python
a = [0, 11, 22]
a[0] = 99 # a is now [99, 11, 22]
a[1] = 88 # a is now [99, 88, 22]
a[5] = 1  # Error b/c a does not have a 6th element.
```

In contrast, if `a` was defined as a tuple, an error would result when we tried to modify one of its elements:

```python
a = (0, 11, 22)
a[0] = 99 # Error
```

## Accessing Multiple Contiguous Elements (slicing)

To access multiple elements in a list, the **colon** notation can be used. In Python, use of the colon operator on a list is referred to as "slicing a list". 

The main way of extracting a slice from an array is with the syntax

```python
listvar[start:stop] # start is inclusive; stop is inclusive!
```

This returns elements `start`, `start + 1`, ..., `stop - 1`.

```python
a = [0, 11, 22, 33, 44] # Create a list
b = a[0:3]              # b contains a[0], a[1], a[2]: b = [0, 11, 22]
b = a[3:5]              # b = [33, 44]
b = a[3:len(a)]         # b = [33, 44]
b = a[1:1]              # same as b = a[1]
```

## Modifying Multiple Contiguous Elements

There is not a simple syntax for doing an operation using native Python. That is, setting 

```python
# Does not work
a = [0, 11, 22, 33, 44]
a[0:2] = -99 # Set first and second elements to -99
```
The NumPy library allows these types of operations.

## Accessing Multiple Non-Contiguous Elements

A list can be subsetted with gaps between selected elements using the syntax

```python
# Extract every step element from start through stop-1
listvar[start:stop:step] 
```

```python
a = [0, 11, 22, 33, 44]
b = a[0:5:2] # b = [0, 22, 44]
b = a[1:5:1] # same as b = a[1:5]
```

If `step` is negative, slicing is done in reverse, e.g.,

```python
a = [0, 11, 22, 33]
b = a[0:4:-1] # b = [33, 22, 11, 0]
b = a[0:4:-2] # b = [33, 11]
```

## Syntactic Sugar for Accessing Elements

Syntactic sugar is a term used for shorthand notation for common operations. Like sugar, use sparingly (code that is too terse and clever can be difficult to read).

```python
listvar[:stop:step]  # No start given; start = 0 assumed
listvar[start::step] # No stop given; stop = len(listvar) assumed
listvar[::step]      # start = 0, stop = len(listvar) assumed
```

```python
a = [11, 12, 13, 14]
a[:2:1] # [11, 12]
a[2::1] # [13, 14]
a[::2]  # [11, 13]
```

# Copy by Value vs. Copy by Reference

When a new list variable is defined based on an existing list, changes to the existing list variable will result in changes to the new list. For example,

```python
a = [0, 11, 22, 33, 44]
b = a       # b is a copy-by-reference of a
b[0] = 88
print(b[0]) # b[0] is 88, as expected
a[0] = 99
print(b[0]) # b[0] is 99!
```

Internally, Python stored `b` as a statement "b is the same as a". For very large arrays, this can save memory. For example, if `a` has 10,000 elements and `b=a`, then internally Python only needs to allocate memory for the statement "b is the same as a" instead of actually storing 10,000 new values in memory.

If you don't want a variable to be copied by reference, one can use the notation `b = a.copy()` or more compactly, `b = a[:]` to copy by value:

```python
a = [0, 11, 22, 33, 44]
b = a.copy() # b is a copy-by-value of a
b[0] = 88
print(b[0])  # b[0] is 88
a[0] = 99
print(b[0])  # b[0] is 88
```

# List Methods

## `append`

`listvar.append(val)` appends `val` to the array.

```python
a = [1, 2, 3]
a.append(99)
print(a) # [1, 2, 3, 99]
```

A common error is to use

```python
a = [1, 2, 3]
b = a.append(99) 
print(b) # None
print(a) # [1, 2, 3, 99]
```

and expect `b = [1, 2, 3, 99]`. 

`append` can be used to create multi-dimensional lists

```python
a = []             # Create an empty list
a.append([11, 22]) # a = [[11, 22]]
a.append([33, 44]) # a = [[11, 22], [33, 44]]
a[0][0] # 11
a[0][1] # 22
a[1][0] # 33
a[1][1] # 44
```

## `insert`

`listvar.insert(i, val)` inserts value `val` before element `i` in `listvar`.

```python
a = [0, 11, 22, 33]
a.insert(1,55) # a = [0, 55, 11, 22, 33]
```

Caution: if the value of `i` is larger than `len(listvar)`, Python assumes you meant `i = len(listvar)`. This can lead to code that runs without error that produces unexpected results.

In the following, 

```python
a = [0, 11, 22, 33]
a.insert(99, -7) # a = [0, 11, 22, 33, -7]
```

`a.insert(99,3)` means insert `-7` before the 99th element in `a`. This does not make sense because `a` has only four elements, but Python allows it.

## `reverse`

`listvar.reverse()` reverses the elements in `listvar`

```python
a = [0, 11, 22, 33]
a.reverse() # a = [33, 22, 11 ,0]
```

## ```index```

## ```count```

## ```sort```

## ```reverse```

## ```copy```
