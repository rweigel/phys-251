```mdextension
Title: Functions
```

A **function** in Python is similar to a function in mathematics. In general, it takes inputs and returns an output.

In the following the input to the built-in function `sum()` is a list and the output is a numeric data type (int, float, etc.)

```Python
s = sum([1, 2]) # One input.
print(s)
# 3
```

Creating a function:

```python
def add_numbers(a, b):
  return a + b

print(add_numbers(3, 4))
# 7
```

Functions can take optional keyword arguments which have default values.

```python
def add_numbers(a, b, print_result=False):
  c = a + b
  if print_result:
    print(c)
  return c

# Does not print the result
add_numbers(3, 4) # Does not print the result

# Does not print the result
add_numbers(3, 4, print_result=False)

# Prints the result
print(add_numbers(3, 4, print_result=True))
# 7
```

Functions are commonly used to simplify code. Whenever you see code that is repeated, consider creating a function to encapsulate the repeated calculation, statement, or action.

In the following program, the call to `print()` is repeated three times and the arguments to print are similar.

```python
a = 3
b = 4
print(f"The sum of {a} and {b} is: {a + b}")

c = 5
d = 6
print(f"The sum of {c} and {d} is: {c + d}")

e = 7
f = 8
print(f"The sum of {e} and {f} is: {e + f}")
```

This program can be simplified:

```python
def print_sum(a, b):
  print(f"The sum of {a} and {b} is: {a + b}")

print_sum(3, 4)
print_sum(5, 6)
print_sum(7, 8)
```

# Problems

1. What is printed when the following is executed?

   ```python
   def print_sum(a, b, sum_word="sum"):
     print(f"The {sum_word} of {a} and {b} is: {a + b}")

   print_sum(3, 4)
   print_sum(3, 4, sum_word="sum")
   print_sum(3, 4, sum_word="total")
   ```

2. Write a function named `multiply_numbers` that multiplies two numbers and optionally prints the result.
