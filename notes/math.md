```mdextension
Title: Basic Math
```

# Built-In Operators

The following operators apply to numbers or variables assigned to a number (e.g., `a`, `b`) that have been assigned a number. (Some operators apply to other data types, which will be covered lated.)

```
a+b     addition
a−b     subtraction
a*b     multiplication
a/b     division
a//b    floor division (round towards -∞); Math symbol: ⌊a/b⌋
a % b   modulo (remainder after division)
−a      negation
a**b    exponent (not a^b!)
```

See also
* [Real Python](https://realpython.com/python-operators-expressions/)
* [W3 Schools](https://www.w3schools.com/python/python_operators_arithmetic.asp)

## Examples

1. Basic arithmetic

   ```Python
   a = 1
   b = 2
   z = a*b + b

   print(z)
   # 4

   print(f"The value of z is {z}")
   # The value of z is 4

   print(f"z = {a}*{b} + {b} = {z}")
   # z = 1*2 + 2 = 4
   ```

2. Modify the `Your code here` line in

   ```python
   x = 10
   # Your code here
   ```

   so that it prints

   ```python
   x = 10; ⌊x/2⌋ = 0
   ```

   _Answer_

   Non-general solution: Our print command will only be correct when `x = 10`.

   ```python
   x = 10
   print(f"x = 10; ⌊10/2⌋ = {10 % 2}")
   # x = 10; ⌊10/2⌋ = 0
   ```

   General solution: Works for any `x`

   ```python
   x = 8
   print(f"x = {x}; ⌊{x}/2⌋ = {x % 2}")
   # x = 8; ⌊x/2⌋ = 0
   ```

## Problems

1. Write a program that prints the value of $2^{10}$

2. An approximation for $2^x$ is $10^{0.3}$. Add code to the following

   ```python
   x = 20
   # Your code here
   ```

   so that it prints

   ```text
   2^20        = 1048576
   10^{0.3*20} = 1000000.0
   ```

3. If I only change the first line of your answer to part 2. from `x = 20` to `x = 10`, it should print

   ```text
   2^20        = 1048576
   10^{0.3*20} = 1000000.0
   ```

   If your solution to part 2. does not do this, modify your code so that it does.

# Built-In Math Functions

These are functions that can be used without needing a package.

```
abs(a)    absolute value of a
min(a)    minimum value of a
max(a)    maximum value of a
round(a)  round a to nearest integer
```

# `math` Package Functions

There are many other [math functions](https://docs.python.org/3/library/math.html) that can be used. To use these functions, you need to `import` them, e.g.,

```Python
import math                     # Import the math module
b = math.log10(100)
print(b)                        # prints '2.0'
print(f"The value of b is {b}") # prints 'The value of b is 2.0'
```

The meaning of `import` will be covered later. For now, think of it as a way of telling Python to add new capabilities.

See also
* Section 1.4 of [Think Python](http://greenteapress.com/thinkpython2/thinkpython2.pdf)
* [Real Python](https://realpython.com/python-operators-expressions/)
* [Python 3 Math module documentation](https://docs.python.org/3/library/math.html)

