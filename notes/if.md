```mdextension
Title: The `if` statement
```

See also:
* https://realpython.com/python-conditional-statements/
* https://www.w3schools.com/python/python_conditions.asp

# Basic Form

The most basic form of the `if` statement is

```Python
if x:
  statement 1
  statement 2
```

Which reads "If the variable or statement `x` is true, evaluate the indented statements". For example, using `x = 2 > 1`.

```Python
x = 2 > 1 # x takes on the value True
if x:
  print("x is True")
```

```Python
if 2 > 1:
  print("2 > 1 is True")
```


## Examples

1. What is printed when the following statements are executed?

   ```python
   a = 1
   print(f"a = {a}")
   if a > 0:
      print(f"a = {a} > 0")
   ```

   <details closed><summary>Answer</summary>
   ```text
   a = 1
   a = 1 > 0
   ```
   </details>

2. What is printed when the following statements are executed?

   ```python
   a = 1
   b = 0
   print(f"a = {a}; b = {b}")
   if a > b:
      print(f"a > b")
   ```

   <details closed><summary>Answer</summary>
   ```text
   a = 1; b = 0
   a > b
   ```
   </details>

3. What is printed when the following statements are executed?

   ```python
   a = 1
   b = 2
   c = b < a
   print(f"a = {a}; b = {b}; c = {c}")
   if c == True: # Omitting the `== True` is optional
      print(f"b < a")
   ```

   <details closed><summary>Answer</summary>
   ```text
       a = 1; b = 2; c = False
   ```
   </details>

4. What is printed when the following statements are executed?

   ```python
   a = True
   b = False
   if a != b:
     print(f"{a} != {b}")
   ```

   <details closed><summary>Answer</summary>
   ```text
   True != False
   ```
   </details>

## Problems

1. What is printed when the following statements are executed?

   ```python
   a = 1
   print(f"a = {a}")
   if a > 0:
      print(f"{a} > 0")
   ```

   <details closed><summary>Answer</summary>
   ```text
   a = 1
   a = 1 > 0
   ```
   </details>

2. What is printed when the following statements are executed?

   ```python
   a = 1
   b = 99
   c = b > a
   print(f"a = {a}; b = {b}; c = {c}")
   if c == True:
      print(f"c is True because {b} > {a}")
   ```

   <details closed><summary>Answer</summary>
   ```text
   a = 1; b = 99; c = True
   c is True because 99 > 1
   ```
   </details>

# `if/else`

A more general form of the `if` statement is

```Python
if test:
  statement T1
  statement T2
  ...
else:
  statement F1
  statement F2
  ...
```

Which reads "If `test` is true, evaluate the indented statements immediately following; otherwise, evaluate the indented statements following `else`". For example,

```Python
if 2 > 1:
  print("2 is greater than 1")
else:
  print("2 is not greater than 1")
```

Results in `2 is greater than 1` being displayed and

```Python
if 2 < 1:
  print("2 is less than 1")
else:
  print("2 is not less than 1")
```

Results in `2 is not less than 1` being displayed.

# `if/elif/else`

The most general form is

```Python
if testA:
  # Evaluated if testA is True
elif testB:
  # Evaluated if testA is False and TestB is true
elif testC:
  # Evaluated if testA and testB are both False and TestC is true
...
else:
  # Evaluated if none of the tests were true
```

The statements associated with the `else` are called "fall-through" statements.

For example, when the following is executed

```Python
a = 3
if a > 5:
  print('A commands')
elif a > 4:
  print('B commands')
elif a > 3:
  print('C commands')
else:
  print('D commands')
```

`D commands` is displayed. If the value of `a` on the first line is changed to 4, then `C commands` is displayed.

## Examples

1. What is printed when the following statements are executed?

   ```python
   a = 2
   if a > 0:
      print(f"{a} is positive")
   else:
      print(f"{a} is not positive")
   ```

   <details closed><summary>Answer</summary>
   ```text
   2 is positive
   ```
   </details>

2. What is printed when the following statements are executed?

   ```python
   a = 3
   if a % 2 == 0:
      print(f"{a} is even")
   else:
      print(f"{a} is odd")
   ```

   <details closed><summary>Answer</summary>
   Recall that `a % 2` is the remainder of `a` divided by 2.
   ```text
   3 is odd
   ```
   </details>

3. What is printed when the following statements are executed?

   ```python
   a = 8
   if a % 4 == 0:
      print(f"{a} is divisible by 4")
   elif a % 2 == 0:
      print(f"{a} is divisible by 2")
   else:
      print(f"{a} is not divisible by 4 and not divisible by 2")
   ```

   <details closed><summary>Answer</summary>
   ```text
   8 is divisible by 4
   ```
   </details>

## Problems

1. Write an `if/else` statement that prints "Positive" if a variable `x` is greater than 0, and "Non-positive" otherwise.

2. Write an `if/else` statement that prints "Even" if a variable `x` is even, and "Odd" otherwise.

3. Write an `if/else` statement that prints "Divisible by 3" if a variable `x` is divisible by 3, and "Not divisible by 3" otherwise.

4. Write and `if/elif/else` statement that prints `Divisible by 7` if a variable `x` is divisible by 7, `Divisible by 5 but not by 7` if it is divisible by 5 and not by 7, and `Not divisible by 7 or 5` otherwise.

# Nested `if` Statements

A nested `if` statement is an `if` statement inside another `if` statement. For example:

```Python
x = 10
if x > 0:
  if x % 2 == 0:
    print(f"{x} is positive and even")
  else:
    print(f"{x} is positive and odd")
else:
  print(f"{x} is not positive")
# 10 is positive and even
```

## Examples

## Problems

# Compound Tests

The test in an `if` statement can be a logical statement involving several test conditions, for example,

```Python
if (2 > 1) and (3 > 1):
  print("Both test conditions true")
```

```Python
if (2 > 1) or (3 > 1):
  print("At least one test condition true")
```

Parentheses can be used to group multiple tests:

```Python
if (2 > 1 and 3 > 1) or (10 == 11):
  print("Compound condition is True")
```

As before, the result of a logical test can be assigned to a variable:

```Python
a = (2 > 1 and 3 > 1) or (10 == 11)
if a:
  print("Compound condition is True")
```

Sometimes it is clearer to break the compound test into parts:

```Python
a = 2 > 1 and 3 > 1
b = 10 == 11
if a or b:
  print("Compound condition is True")
```
