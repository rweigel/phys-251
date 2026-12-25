# Iteration

## Motivation

Almost all simulations of physical models require repeating calculations.

In computing, '''iteration''' means "repeat calculation".  Simulating a model of a physical system usually requires '''iteration'''.

For example, suppose the population of the number of rabbits on an island doubles every year and the population was initially `10` rabbits.  The population in year `2` could be computed by entering

```python
P = 10   # Assign to a variable named P the value 10.
P = 2*P  # Assign to a variable named P the previous value of P times 2.
```

To compute the population in year 5, the following could be entered

```python
P = 10   # Year 1
P = 2*P  # Year 2
P = 2*P  # Year 3
P = 2*P  # Year 4
P = 2*P  # Year 5
```

The command `P = 2*P` has been repeated four times.  Recall that Python ignores everything after and including the `#`

Suppose that you want to compute the population in year `1000` and don't want to type all the commands required to do the computation.  There are several types of short-hand syntax for '''iteration'''.  The most commonly used is the `for` loop syntax.  (In programming, the word "loop" means repeat).  The `while` loop can also be used for '''iteration'''.  The key task in programming with '''iteration''' is finding the parts of the program that can be repeated and re-written using short-hand syntax.

## For Loop Basic Pattern

A `for` loop is short-hand syntax that allows you to re-write a set of statements as something that (usually) requires fewer lines.

Long-hand pattern:

```python
P = 2*P
P = 2*P
P = 2*P
P = 2*P
```

Short-hand using `for loop`:

```python
for i in [0,1,2,3]: # Line A.
  P = 2*P           # Line B.
```

The lines in this statement are interpreted as:

* Line A: Set an '''index variable''' `i` to the first value in the array `[0,1,2,3]`. Note that an index variable does not always have to be `i`. As long as it is a valid variable, it can be used as an index variable. For example, `m, n, b1, J, etc.` would all be valid names for an index variable.
* Line B: Do the computation `P = 2*P`. If all of the possible values of `i` in the list `[0,1,2,3]` have been used, continue to the next unindented line.  Otherwise, repeat line B again with the next value of `i` in the list (which is `1`).

In this example, there was only one indented line after the `for` line. This is not required.  Later, there will be multiple indented lines.

## For Loop Basic Pattern

This is an example of replacing a basic pattern with a `for` loop. Note that the first line does not fit the pattern and cannot be shortened.

Original program:

```python
P = 10
P = 2*P
P = 2*P
P = 2*P
P = 2*P
```

Shorthand using `for loop`:

```python
P = 10
for i in [1,2,3,4]:
  P = 2*P
```

What will happen if you replace `i in [0,1,2,3]` with `i in [7,8,9,10]` or `i in [1,3,5,7]`?

In this case, you will get the same result. The indented part (the '''body''' of the `for` loop) after the `for` line is repeated as many times as there are numbers in the list associated with `i`.  Because the body of the `for` loop does not reference the index variable `i`, it does not matter what numbers are in the square brackets, only that there are four numbers.

As we will see, if the body of the `for` loop includes a reference to `i`, the result will depend on the list associated with the index variable.

## Syntax Rules

* The code after the `for` line that is to be iterated must be indented.
* The `for` statement must be lower case.
* The line that starts with `for` must end with a semicolon. The most common syntax error is due to the missing semicolon.

## Basic Pattern Example I

Original program:

```python
x = 10
x = x + 1
x = x + 1
x = x + 1
x = x + 1
x = x + 13
```

The middle `x=x+1` statements are repeated four times, so they can be re-written using a `for` loop:

```python
x = 10
for i in [0,1,2,3]:
  x = x+1
x = x + 13
```

This will give the same result:

```python
x = 10
for i in [1,5,10,20]:
 x = x+1
end
x = x + 13
```

## Basic Pattern Example II

Original program:

```python
a = 0
z = a+1
a = z+1
z = a+1
a = z+1
```

In this case, there are pairs of repeated lines, so there are two lines in the body of the `for` loop: 

```python
a = 0
for i in [1,2]:
  z = a+1
  a = z+1
```

A change in values of list associated with the index variable will give the same result:

```python
a = 0
for i in [99,101]:
  z = a+1
  a = z+1
```

## For Loop General Pattern

Thus far, we have used the number of values between the square brackets as an indicator of how many times the repeated part should be repeated.  What is actually happening when we enter

```python
for i in [1,2]
  P = 2*P
end
```

is that Python is executing the commands

```python
 i = 1
 P = 2*P
 i = 2
 P = 2*P
```

That is, prior to executing the commands in the body of the `for` loop, Python is assigning a value to the '''index variable'''.

## General Pattern Example I

The set of commands on the left are equivalent to the set of commands on the right.

```python
for i in [1,2,3,4]:
  a = i*i
```

```python
i = 1
a = i*i
i = 2
a = i*i
i = 3
a = i*i
i = 4
a = i*i
```

The set of commands on the left are equivalent to the set of commands on the right. Note that because the index variable `i` appears in the body of the `for` loop, their actual values matter; a different set of four numbers in the list associated with `i` will give different values for `a`.

```python
for i in [10,11,12,14]:
  a = i*i
```

```python
i = 10
a = i*i
i = 11
a = i*i
i = 12
a = i*i
i = 14
a = i*i
```

## General Pattern Example II

In this example, the first two lines do not fit a pattern, but the rest follows the pattern of an index variable being assigned a value and then a statement using the index variable.

```python
i = 1
a = 13
i = 2
a = i*i
i = 3
a = i*i
i = 4
a = i*i
```

```python
i = 1
a = 13
for i = [2,3,4]
  a = i*i
```

## General Pattern Example III

In this example, only the part after the first two lines fits the basic pattern and the repeated part takes up two lines.  That is, the statements

```python
a = i*i
a = a+1
```

are repeated three times.

```python
i = 1
a = 13
i = 2
a = i*i
a = a+1
i = 3
a = i*i
a = a+1
i = 4
a = a+1
a = i*i
```

```python
i = 1
a = 13
for i in [2,3,4]:
  a = i*i
  a = a+1
```

## Populating a List

The index variable can be used to populate elements of a list:

```python
A = [] # Declare A to be a list variable
for i in [0,1,2]:
  A.append(i*i) # Append result of i*i calc to end of A
print(A) # [0, 1, 4]
```

is the same as

```python
A = [0*0, 1*1, 2*2]
print(A)
```

## Populating a List Examples

'''Problem:''' Create the list `A = [2,3,4,5]` and then display it

'''Answer:'''

```python
A = [] # Declare A to be a list variable
for i in [2,3,4,5]:
  A.append(i)
print(A)
```

'''Problem:''' Create the lists `A = [2,3,4,5]` and `B = [0,1,2,3]` and then display them.

'''Answer:'''

In this problem, `A` and `B` each have four elements. We could create them using two `for` loops

```python
A = []
for i in [2,3,4,5]:
  A.append(i)
print(A)
B = []
for i in [0,1,2,3]:
  B.append(i)
print(A)
print(B)
```

In general, code with fewer loops will run faster. So it is more efficient to use

```python
A = []
B = []
for i in [0,1,2,3]:
  A.append(i+2)
  B.append(i)
print(A)
print(B)
```

'''Problem:''' Create the array `A = [5,4,3,2,1]` using `for i in [0,1,2,3,4]:`

'''Answer:'''

```python
A = []
for i in [0,1,2,3,4]:
  A.append(5-i)
print(A) # [5, 4, 3, 2, 1]
```

## The `range` function

The notation

```python
for i in [0,1,2,3,4]:
```

is acceptable, but most often instead of specifying a list of values for the index variable, the `range` function is used. This is especially useful when the list would need to be very long.

Instead of writing:

```python
for in [0,1,2,3,4,5,6,7,8,9]:
```

we can write:

```python
for i in range(10):
```

which is read, "Start at 0 and increment in steps of 1. Stop at 10-1.".

The range function can be used to start counting at a number other than zero and can also be used to count in steps.

### Stop Only

```python
for i in range(stop): # Equiv. to for i in [0, 1, ..., stop-1]
```

For example,

```python
for i in range(3): # range(3) -> [0, 1, 2]
  print("i =", i)
```

will print

```python
i = 0
i = 1
i = 2
```

### Start and Stop

```python
for i in range(start, stop):
```

is equivalent to

```python
for i in [start, start+1, start+2, ..., stop-1]:
```

For example,

```python
for i in range(3, 6): # range(3, 6) -> [3, 4, 5]
  print("i =", i)
```

will print

```python
i = 3
i = 4
i = 5
```

### Start, Stop, and Step

```python
for i in range(start, stop, step):
# Equiv. to for i in [start, start+step, start+2*step, stop-1]:
```

is equivalent to

```python
for i in [start, start+step, start+2*step, ..., stop-1]:
```

For example,

```python
for i in range(3, 9, 2):
  print("i =", i)
```

will print

```python
i = 3
i = 5
i = 7
```

`step` can be a negative number provided that `stop <= start`

```python
for i in range(9, 0, -2):
  print("i =", i)
```

will print

```python
i = 9
i = 7
i = 5
i = 3
i = 1
```

## Iteration using `while`

A second method of repeating commands involves the use of the `while` statement.  The loop executes as long as the test condition is true. The general syntax is

```python
while test:
  Commands
```

In the following example, the commands `P=1.1*P` and `i = i+1` are repeated provided that `P` is less than 1000.  The last line of the program displays the last value of `P`.

```python
i = 0
P = 100
while (P < 1000):
  P = 1.1*P;
  i = i+1;
print("Final value of P =", P)
print("Final value of i =", i)
```

## `break`

The `break` command can be used to terminate the execution of a `while` or `for` loop. In the following program, the value of `i` is checked before it is printed out. If `i > 10`, execution of the loop terminates. The result is the numbers 0, 1, ..., 10 are printed.

```python
for i in range(100):
  if i > 10:
    break
  print(i)
print("Done with loop")
```

The result is that the following is displayed.

```python
0
1
2
3
4
5
6
7
8
9
10
Done with loop
```

## `continue`

The continue statement can be used to block the execution of code that follows it in the body of a `for` or `while` loop. For example

```python
for i in range(20):
  if i < 10:
    continue # Don't execute following lines if i < 10
  print("i = ", i)
```

The result is that the following is displayed.

```python
10
11
12
13
14
15
16
17
18
19
```

## Problems

### Basic pattern

Can any part of the following be re-written using a `for` loop?

```python
b = 1
b = b+1
b = b+1
b = b+1
```

Answer

The line `b = b+1` is repeated three times, so these three lines can be re-written using a `for` loop.

### Basic pattern 

Can any part of the following be re-written using a `for` loop?

```python
b = 1
b = b+1
c = 2*b
b = b+1
c = 2*b
b = b+1
c = 2*b
```

Answer

The two lines `b = b+1` and `c = 2*b` appear three times. These two lines could be placed in a `for` loop.

### Syntax

What is the syntax error in each of the following `for` loops?

```python
for i = [1,2]:
  a = i
```

Answer

The line `for i = [1,2]` should be `for i in [1,2]`.
  
```python
for i in [1,2]:
a = i
```

Answer

The `for` has no body. Execution of this code will lead to an error "IndentationError: expected an indented block".

```python
for j in [1,2,3]:
  c = a + j
```

Answer

The variable `a` was never defined.

### Syntax

Are these two sets of commands equivalent?

```python
i = 1
b = 3+i
i = 2
b = 4+i
```

```python
for i in [1,2]:
  b = 3+i
```

<details><summary>Answer</summary>
These two sets of commands are not equivalent. To make them equivalent, the statements on the left should have read:
```python
i = 1
b = 3+i
i = 2
b = 3+i
```
</details>

### Syntax

What will happen when these commands are executed?

```python
for i in [3,4]:
  b = 3+i
  print(i, b)
```

Answer

The following will be displayed

```python
3 6
4 7
```

### Syntax

What will happen when these commands are executed?

```python
b = 0
for i in [3,4]:
  print(i, b)
  b = 3+i
  print(i, b)
```

Answer

```python
3 0
3 6
4 6
4 7
```

### Syntax with `range`

What will happen when these commands are executed?

```python
for i in range(3):
  print(i)
```

What will happen when these commands are executed?

```python
for i in range(3, 6, 1):
  print(i)
```

What will happen when these commands are executed?

```python
for i in range(1, 10, 2):
  print(i)
```

### Populating a List

What will be displayed when the following programs are executed? If an error message is displayed, describe the reason for the error.

```python
A = []
for k in [9, 10, 11]:
  A.append(k+1)
print(A)
```

```python
A = []
B = []
for k in [9, 10, 11]:
  B.append(k)
  A.append(B[k-9])
print(A)
print(B)
```

### Converting Statements to a `for` Loop

Rewrite the last four lines in the following using a `for` loop.

```python
A = [1,2,3,4]
A[0] = A[0] + 0
A[1] = A[1] + 1
A[2] = A[2] + 2
A[3] = A[3] + 3
```

Answer

```python
A = [1,2,3,4]
for i in range(4):
  A[i] = A[i] + i
```

Predict what will be printed when the following lines are executed.

Rewrite the last four lines in the following using a `for` loop.

```python
A = [1, 2, 3, 4]
B = [11, 12, 13, 14, 15]
A[0] = A[0] + B[1]
A[1] = A[1] + B[2]
A[2] = A[2] + B[3]
A[3] = A[3] + B[4]
print(A)
```

Answer

```python
A = [1, 2, 3, 4]
B = [11, 12, 13, 14, 15]
for i in range(4):
  A[i] = A[i] + B[i+1]
```

Predict what will be printed when the following lines are executed.

Rewrite the last four lines in the following using a `for` loop.

```python
A = [11, 12, 13, 14, 15]
A[0] = A[0] + A[1]
A[1] = A[1] + A[2]
A[2] = A[2] + A[3]
A[3] = A[3] + A[4]
print(A)
```

Answer

1. `[23, 25, 27, 29, 15]` is printed.

2.

```python
A = [11, 12, 13, 14, 15]
for i in range(4):
  A[i] = A[i] + A[i+1]
print(A)
```

### Converting a `for` Loop to a Sequence of Statements

Re-write the repeated commands using a `for` loop.

```python
b = 1.0
b = b + b*0.1
b = b + b*0.1
b = b + b*0.1
b = b + b*0.1
print(b)
```

Answer

```python
b = 1.0
for i in range(4):
  b = b + b*0.1
print(b)
```

Re-write the repeated lines with `append` using a `for` loop.

```python
A = [11, 12, 13, 14]
B = [20, 21, 22, 23]
C = []
C.append(A[1] + B[0])
C.append(A[2] + B[1])
C.append(A[3] + B[2])
print(C)
```

Answer

```python
A = [11, 12, 13, 14]
B = [20, 21, 22, 23]
C = []
for i in range(0, 3): # or for in [0, 1, 2]
  C.append(A[i+1] + B[i])
print(C)
```

### Creating a List with a `for` Loop

Create the list `A = [9, 10, 11, 12]` using a `for` loop.

Answer

```python
A = []
for i in range(0, 4):
  A.append(i + 9)
print(A)
```

or

```python
A = []
for i in range(9, 13):
  A.append(i)
print(A)
```

Create the list `A = [9, 12, 15, 18, 21, 24]` using a `for` loop.

Answer

```python
A = []
for i in range(9, 25, 3):
  A.append(i)
print(A)
```

Create the list `A = [9, 6, 3, 0]` using a `for` loop.

Answer

```python
A = []
for i in range(0, 4):
  A.append(9-i*3)
print(A)
```

or

```python
A = []
for i in range(9, 0, -3):
  A.append(i)
print(A)
```

### Computation using `for` loop

Write a `for` loop that adds all of the elements in a list of arbitrary length. Do not use the `sum` function.

Answer

Without a `for` loop, an algorithm is

```python
A = [11,12,13,14]
s = A[0] # s is sum variable
s = s + A[1]
s = s + A[2]
s = s + A[3]
```

```python
A = [11,12,13,14]
s = 0 # sum variable
for i in range(len(A)):
  s = s + A[i]
print(s)
```

### Computation using `for` loop

Write a `for` loop that computes the sum of the squares of all elements in an array.  For example, if the array is A = [1,2,3,4,5], the sum should be 1 + 4 + 9 + 16 + 25 = 55.  Do not use the functions `sum` function or functions from external libraries (i.e., no `import` statements).

### Computation using `for` loop

An object travels at a constant velocity of 10 m/s. Create a list named `x` that contains the position of the object at times \(t=0, 0.1, 0.2, ..., 2.0\) seconds. Use a `for` loop for the computation of the elements of `x`. Assume the initial position is \(x=0\). When executed, your program should display the values of `t` and `x` in the form

```text
time position
0.0 0.0
0.1 1.1
0.2 2.2
...
2.0 22.0
```

with the `...` replaced with values for `t=0.2` to `2.0`.

Answer

For more complex problems, it is often easier to write a solution without a for loop before attempting to write a solution using a for loop.

```python
# Without a list or a for loop for first few steps
t = 0    # Initial time
x = 0.0  # Initial position
v = 11.0 # Object's velocity
print('time position')
print('{0:.1f} {1:.1f}'.format(t,x))

t = 0.1
x = v*t
print('{0:.1f} {1:.1f}'.format(t,x))

t = 0.2
x = v*t
print('{0:.1f} {1:.1f}'.format(t,x))

t = 0.2
x = v*t
print('{0:.1f} {1:.1f}'.format(t,x))
```

```python
# With a list but no for loop for first few steps
t = 0    # Initial time
x = [0.0]  # Initial position
v = 11.0 # Object's velocity

print('time position')
print('{0:.1f} {1:.1f}'.format(t,x[0]))

t = 0.1
x.append(v*t) # Appended array element is position at time t
print('{0:.1f} {1:.1f}'.format(t,x[1]))

t = 0.2
x.append(v*t)
print('{0:.1f} {1:.1f}'.format(t,x[2]))
```

```python
# With a list and for loop
v = 11;
x = []
print('time position')
for i in range(0, 21):
    t = i/10  # t will have values of 0.0, 0.1, ..., 2.0
    x.append(v*t)
    print('{0:.1f} {1:.1f}'.format(t,x[i]))
```

### Computation using `for` loop

Your bank balance grows by an amount of 5% compounded on the last day of each year.  Your initial deposit is $100.  

Create a list named `b` that contains balance at the end of each year after compounding. Use a `for` loop for the computation of the elements of `b`. When executed, your program should display the year and balance.

```text
year balance
1    105.0
2    110.2
...
9    155.1
```

with the `...` replaced with values for years 1-8.

Answer

For more complex problems, it is often easier to write a solution without a `for` loop before attempting to write a solution using a `for` loop.

```python
# Without a list or a for loop for first 4 years
r = 0.05 # Interest rate
b = 100  # Initial account balance

print('year balance')
y = 1
b = b + b*0.05 # Balance at end of year 1 (after compounding)
print('{0}    {1:.1f}'.format(y, b))

y = 2
b = b + b*0.05 # Balance at end of year 2 (after compounding)
print('{0}    {1:.1f}'.format(y, b))

y = 3
b = b + b*0.05 # Balance at end of year 3 (after compounding)
print('{0}    {1:.1f}'.format(y, b))

y = 4
b = b + b*0.05 # Balance at end of year 4 (after compounding)
print('{0}    {1:.1f}'.format(y, b))
```

```python
# With a list but no for loop for first 4 years

r = 0.05  # Interest rate
b = [100] # List of balances

print('year balance')

y = 1
b.append(b[y-1] + b[y-1]*r) # Append new balance to array
print('{0}    {1:.1f}'.format(y, b[y]))

y = 2
b.append(b[y-1] + b[y-1]*r) # Append new balance to array
print('{0}    {1:.1f}'.format(y, b[y]))

y = 3
b.append(b[y-1] + b[y-1]*r) # Append new balance to array
print('{0}    {1:.1f}'.format(y, b[y]))

y = 4
b.append(b[y-1] + b[y-1]*r) # Append new balance to array
print('{0}    {1:.1f}'.format(y, b[y]))
```

```python
# With list and for loop
r = 0.05  # Interest rate
b = [100] # List of balances

print('year balance')
for y in range(1,11):
    b.append(b[y-1] + b[y-1]*r) # Append new balance to array
    print('{0}    {1:.1f}'.format(y, b[y]))
```
