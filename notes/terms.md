```mdextension
Title: Terminology
```

# Copy by {reference, value}

# Terminology

# Comment

# String

# Character

# Command Line

# Interpreter

# Interactive Development Environment (IDE)

# Terminal/Console

# Standard Out

# Data Type

# Data Structure

## List

## Tuple

## Dict

## Class

# Assignment

# Variable

# Function

Take arguments and keyword arguments and possibly return a value.

In programs, one often assigns values to variables.

```python
a = 2
b = 3
c = a*b 
```

Technically, `a=2` means

> The value of 2 is assigned to the variable named `a`

or

> The variable named `a` was set to 2

and **not**

> `a` equals 2

To see why "`a` equals 2" is not correct, consider

```python
a = 1
a = a + 1
```

If one uses algebra on the last line, you will conclude `0 = 1`!

See also
* [Section 1.2.4 of Structure and Interpretation of Computer Programs](https://wizardforcel.gitbooks.io/sicp-in-python/content/2.html)

# Methods

A **method** is an operation that applies to a certain data structure. It has similarities to **functions**, but the syntax is slightly different:

```python
L = [1, 2]
L.append(99) # Append the value 99 to list L.
print(L) # [1, 2, 99]
```

The inputs to the operation of `append` are the list `L` and the number `99`. In the above example, the output of the operation of `L.append(99)` is ignored (because it is not assigned to a variable). The output of the operation can be thought of as the modified version of `L`.

The output of a method operation can be assigned to a variable, but often it is not useful

```python
L = [1,2]
x = L.append(99) # Append the value 99 to list L.
print(L) [1, 2, 99]
print(type(x)) # NoneType
```

# Modules

A **module** is a collection of **functions**. In an advanced command line interface such as IPython or Spyder, _tab completion_ can be used to list all of the functions available in a module (e.g., by entering `math.` and then pressing the `TAB` key.).

There are two ways to import the functions in the module. The standard method is to use `import MODULENAME` as in

```python
# Recommended method 1.
import math # Import the math module
print(math.log10(100)) # 2.0
```

One advantage of this approach is that you know which module a function being used is from, which makes looking up documentation easier. One disadvantage is that the name of a basic function must be preceded by the name of the module, which makes the code longer.

To avoid having to prefix functions in the math module by `math`, one can import the functions that will be used using `from math import` as in

```python
# Recommended method 2.
from math import log10 # Import the log10 function
from math import sin   # Import the sin function
print(log10(100)) # 2.0
print(sin(0)) # 0.0
```

All of the functions and attributes of a module can be imported using `*`:

```python
# Not recommended
from math import *
print(log10(100)) # 2.0
print(sin(0)) # 0.0
```

The disadvantage of this approach is that you may have defined a variable with the same name as an attribute or function in the `math` module. This is called a __name collision__ or __name conflict__. The problem with the following program is that a reader may see the first import statement, scan down to the last line and expect `print(e)` to display `2.718281828459045` because they did not see that `e` was redefined. For example

```python
# Not recommended; example of where import * can
# create confusion.
from math import *
# Print the value of e from the math module
print(e) # 2.718281828459045

# ... many lines of code later

# User-defined variable replaces math module's e
e = 37.1

# ... many lines of code later
print(e) # 37.1
```

Sometimes you will see the name used to access functions in a module changed using the import statement. In the following, the import statement indicates that functions and attributes of the math module are accessed by prefixing a function name using `m` instead of `math`.

```python
import math as m # Not recommended b/c few people do this
print(m.log10(100)) # 2
```

The choice of a shorter name is dictated by convention that is given in the examples of the documentation for a module. For example, the following are common conventions for importing two popular modules

```python
import matplotlib as mpl
import numpy as np
```

References:
1. [https://docs.python.org/3/tutorial/modules.html](https://docs.python.org/3/tutorial/modules.html)

# Objects

Thus far, I have used the term **variable**, e.g.,

```python
# Assign value 1 to variable named a. 
# a will have an integer data type.
a = 1 
```

In many programming languages,  **variable** is the correct term, but in Python technically what we commonly refer to as variables are **objects**.

```python
a = 1 # a is an object of class 'int'
print(type(a)) # <class 'int'>
```

Every type of object in Python has associated **attributes** and **methods**  (covered previously). In Spyder and IPython, the attributes and methods can be seen by entering a variable name followed by a dot and then pressing the tab key (referred to as "tab completion").

```python
a = 1.1 
# Enter a. and then the TAB key to see a.as_integer_ratio, a.is_integer, etc.
```

A quick way of determining the attributes and  methods associated with an object is to use tab completion and then experiment:

```python
a = 0.75
print(a.as_integer_ratio()) # (3, 4)
print(a.is_integer()) # False
```

To find documentation for a method that can be used on an object, use `help(objname)`, e.g.,

```python
help(a.is_integer)
```

A Python list object has several methods, one of which is `reverse`.

```python
b = [9, 10] # b is a list object
b.reverse() # reverse is a method that reverses the order of elements in a list
print(b) # [10, 9]
```

# Attributes

Some objects and modules have attributes. These are usually constants or quantities that are pre-calculated.

```python
import math    # Import math module
print(math.pi) # 3.141592653589793
print(math.e)  # 2.718281828459045
```

A key difference in notation when using an attribute versus a method is a method does not take arguments.

```python
import math        # Import math module
print(math.pi)     # Correct usage
print(math.pi())   # Error b/c pi is an attribute and not a method
print(math.pi(10)) # Error b/c pi is an attribute and not a method
```

In NumPy, the primary data object is called an `ndarray`, which has attributes that indicate its shape and size.

```python
import numpy as np

# Create 2x3 ndarray
A = np.array([[1, 2, 3],[1, 1, 1]])
print(A)
# [[1 2 3]
#  [1 1 1]]

# Use size attribute to find number of elements in A
print(A.size) # 6

# Use shape attribute to find number of rows and columns in A
print(A.shape) # (2, 3)

# Use flatten method to create a 1-D ndarray
B = A.flatten()
print(B) # [1 2 3 1 1 1]
print(B.size)  # 6
print(B.shape) # (6,)
```
