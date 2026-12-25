
# NumPy

See also [Numerical Python: Scientific Computing and Data Science Applications with Numpy, SciPy and Matplotlib](https://www.amazon.com/Numerical-Python-Scientific-Applications-Matplotlib/dp/1484242459)

## Importing

At the start of any program that uses NumPy, import it using `import numpy as np`, e.g., 

```python
import numpy as np
print(np.pi) # Prefix Numpy usage with np
```

As with [Matplotlib's](#matplotlib) import statement, the last string, in this case `np`, can vary

```python
import numpy as npy # Sometimes npy used instead of np
print(npy.pi) # Prefix Numpy usage with npy
```

## Arrays

The general-purpose data structure in NumPy is the `ndarray` (as in N-dimensional array). It is an analog to the Python list. 

Whereas a list can contain values with different data types, a NumPy ndarray can only contain values with a single data type.

To review, a Python list can be created using the square bracket notation

```python
L = [1, 2.1, 'zz'] # List with a mix of data types - int, float, and string
dir(L) # List all methods of L
```

The `dir` command lists all of the methods that apply to a list object such as `append`. (Ignore the ones that start with underscores for now.)

There are many ways to create a NumPy ndarray; the most basic uses the function `array` with an argument of a list.

```python
import numpy as np
L = [1, 2, 3]
A = np.array(L) # Converts list L to a NumPy ndarray
type(A) # numpy.ndarray
dir(A) # List all methods of A
```

The list of methods and attributes displayed for the ndarray object `A` is much longer and contains mathematical operations such as `dot`, `min`, and `max`. Three of the key attributes that you will use are `shape`, `size`, and `dtype`:

```python
import numpy as np
A = np.array([1, 2, 3])
print(A.shape) # (3, ) # Notation explained below
print(A.size)  # 3
print(A.dtype) # int64
```

A key restriction on a ndarray is that all elements are of the same data type. This is the reason that a ndarray can have a method `max` and `min` and why ndarrays can be multiplied and added. If a list contained strings and numbers, these operations are ill-defined.

```python
import numpy as np
A = np.array([1, 2, 3])
print(L.max()) # Error b/c what is the max of 1, 2, and 'zz'?
# Error msg is "list object has no attribute 'max'".  

# This works as expected.
print(A.max()) # 3
```

## Array Shape

The shape of a ndarray is the number of rows and columns and additional dimensions. 

```python
import numpy as np
M = np.array([[1, 2, 3], [3, 4, 5]]) # Create ndarray from list of lists
print(M)
print(M.shape) # (2, 3) - two rows, three columns
```

The shape of NumPy ndarray is a tuple, not a list. Because tuples cannot be modified, this serves as a hint that an operation such as `s = M.shape; s[0] = 9` cannot be used to change the size of an array.

Going back to the first example, the trailing comma in the shape of `(3, )` needs to be explained.

```python
A = np.array([1, 2, 3])
print(A)
print(A.shape) # (3, )
```

Based on the matrix example, where `M.shape = (2, 3)`, one may have expected `A.shape` to be `(3)` instead of `(3, )`. The short explanation is that the `(3, )` can generally be interpreted as meaning the same as `(3)` and the trailing comma can be ignored.

<details>
<summary>Long answer</summary>
The trailing comma is returned in the tuple for the shape of a 1-D array because 

1. a tuple with one element such as `(3)` is the same thing as `3` in Python and
2. code that uses NumPy is simpler if `A.shape` is always a tuple.

To see point 1., consider
```python
t = (3)
print(type(t)) # int
print(t[0]) # Error
len(t) # Error

t = (3, )
print(type(t)) # tuple
print(t[0]) # 3
len(t) # 1
```

As a compromise, the unintuitive notation `(3, )` is used for the shape of 1-D NumPy arrays (and single-element tuples in general). The existence of the comma tells Python that the quantity in parenthesis is actually meant to be a tuple.

See also [https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences].

The reason that the Python interpreter can't conclude `(3)` is a tuple is in math operations is it is acceptable to wrap a number in parenthesis and so I expect `(3)*1` to mean `3*1` and not a tuple times a scalar.
</details>

## Array Size

The size of an array is simply the number of elements. For example, a \(3\times 2\) array has \(3\cdot 2\) elements

```python
import numpy as np
M = np.array([[1, 2, 3], [3, 4, 5]])
print(M.size) # 6
```

The size of an array could also be computed from the product of the elements in the `shape` tuple:

```python
import numpy as np
M = np.array([[1, 2, 3], [3, 4, 5]])
N = M.size    # N = 6 
s = M.shape   # s = (3, 2)
N = s[0]*s[1] # N = 6

M = np.array([M, M]) # Create a 3-D array
N = M.size           # N = 12 
s = M.shape          # s = (3, 2, 2)
N = s[0]*s[1]*s[2]   # N = 12
```

## Array dtype

Every NumPy array has a data type attribute `dtype` that indicates how the numbers are stored internally. When the `np.array` function is used to convert a list to a NumPy array, the chosen dtype depends on the elements in the list.

```python
import numpy as np
A = np.array([1, 2, 3])
print(A.dtype) # int32

A = np.array([1., 2., 3.])
print(A.dtype) # float64
```

The data type can be explicitly set using the `dtype` keyword.

```python
import numpy as np
A = np.array([1, 2, 3], dtype=np.float64)
print(A.dtype) # float64
```

There are many other possible `dtype`s -- see the [NumPy documentation](https://docs.scipy.org/doc/numpy/user/basics.types.html). In general, using `np.float64` is the safest choice.

## Creating Arrays

See also [NumPy array creation](https://docs.scipy.org/doc/numpy/reference/routines.array-creation.html).

The four most common functions for creating arrays are `full`, `zeros`, `ones`, and `emtpy`.

`full` can be used to create an array with a default value. When initializing an array, using `full` with a default value of `np.nan` is often the best option because it is defensive: If you have an index error when populating the array such that an element is not modified, the error will appear when you to an operation such as a sum or product that give an unexpected `nan` result. If your initial array is set to all zeros or ones, or arbitrary values using `np.empty`, the error will not be as obvious.

```python
import numpy as np
A = np.full((3, 4), np.nan)
print(A)
# [[nan nan nan nan]
#  [nan nan nan nan]
# [nan nan nan nan]]
```

`zeros` creates an array of a given size with all elements set to 0.

```python
import numpy as np
A = np.zeros((3,4)) # default is dtype=np.float64
# or
A = np.zeros((3,4), dtype=np.float64)
print(A)
#[[0. 0. 0. 0.]
# [0. 0. 0. 0.]
# [0. 0. 0. 0.]]
```

`ones` creates an array of a given size with all elements set to 1.

```python
import numpy as np
A = np.ones((3,4)) # default is dtype=np.float64
# or
# A = np.ones((3,4), dtype=np.float64)
print(A)
#[[1. 1. 1. 1.]
# [1. 1. 1. 1.]
# [1. 1. 1. 1.]]
```

`empty` creates an array of a given size with arbitrary values. The advantage of using this function is that it is faster than `ones` and `zeros` -- when an array is created using `zeros` or `ones`, the program needs to do two things (1) find memory to store the array values and (2) set all of the values. With `empty`, step (2) is skipped and the values that appear depend on what was located in the previously allocated memory slots.

```python
import numpy as np
A = np.empty((3, 4)) # default is dtype=np.float64
# or
# A = np.empty((3, 4), dtype=np.float64)
print(A) # Ouptut will vary
```

## Initializing Arrays

### With NaNs

Arrays can be initialized with values other than zero and one. Probably the safest approach is to start with an `ndarray` of all NaN (Not-a-Number) values:

```python
import numpy as np
A = np.full((3, ), np.nan) 
print(A)
# [nan nan nan]
```

The motivation for initialization with NaNs is that coding errors become more obvious. The following program intends to set a value to each element in an array and then print the sum, but there is an error so that the last value is never set. When executed, the sum `nan` is printed:

```python
import numpy as np
A = np.full((4, ), np.nan)
for i in range(len(A)-1): # Error is that this should be len(A)
    A[i] = i
print(np.sum(A)) # nan - you know something went wrong
```

In contrast, if the values of `A` were initialized to zero, this coding error may not have been noticed:

```python
import numpy as np
A = np.zeros((4, ))
for i in range(len(A)-1): # Error is that this should be len(A)
    A[i] = i
print(np.sum(A)) # 3, but should be 7
```

There are [other initialization methods](https://stackoverflow.com/questions/1704823/initializing-numpy-matrix-to-something-other-than-zero-or-one) that should be considered if execution speed is a concern, e.g.,

```python
import numpy as np
A = np.empty((3, )) # Multiply each element by NaN.
A[:] = numpy.nan # Set each element to NaN
# or
# A = np.full((3, ), np.nan)
# or
# A = np.empty((3, )) 
# A.fill(numpy.nan)
```

See also [this StackOverflow question](https://stackoverflow.com/questions/1704823/create-numpy-matrix-filled-with-nans).

###  With Equally Spaced Values

The functions [`arange`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.arange.html) and [`linspace`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.linspace.html) are both used to create an 1-D `ndarray` with equally spaced values. 

Either of the two functions can be used to create arrays with equally spaced values, but the NumPy documentation recommends that
* `arange` should only be used to create an ndarray with integer values, e.g., `[1., 2., 3.]`
* `linspace` should be used to create an ndarray with non-integer values, e.g., `[0.1, 0.2, 0.]`

Important:
* stop values are exclusive for arange (last value is stop-1)
* stop values are inclusive for linspace (last value is stop)

`arange`

1. `arange(stop)` Gives `[0, 1, ..., stop-1]`
2. `arange(start, stop)` Gives `[start, start+1, ..., stop-1]`. `stop > start` is required to give non-empty result
3. `arange(start, stop, step)` When `step` is given, `start` and/or `stop` can be negative, as can `step`.

```python
print(np.arange(5))        # [0 1 2 3 4]

print(np.arange(2, 5))     # [2 3 4]
print(np.arange(-2, 3))    # [-2 -1 0 1 2]
print(np.arange(-5, -1))   # [-5 -4 -3 -2]

print(np.arange(1, 6, 2))    # [1 3 5]
print(np.arange(6, 1, -2))   # [6 4 2]
print(np.arange(0, -10, -2)) # [6 4 2]
print(np.arange(-6, -9, -1)) # [-6 -7 -8]
```

`linspace`
1. `linspace(start, stop)` Gives 50 equally spaced values with a first value of `start` and last value of `stop`.
2. `linspace(start, stop, num)` Gives `num` equally spaced values with a first value of `start` and last value of `stop`.

```python
print(np.linspace(0, 1, 5))  # [0. 0.25 0.5  0.75 1.]
print(0.25*np.arange(0, 5))  # [0. 0.25 0.5  0.75 1.]

print(np.linspace(0, 5, 5))  # [0. 1.25 2.5 3.75 5.]

print(np.linspace(0, 5, 6))  # [0. 1. 2. 3. 4. 5.]

print(np.linspace(0, -5, 6)) # [0. -1. -2. -3. -4. -5.]
```

**Example**

```python
# Create B = [0, 0.1, 0.2, 0.3, 0.4, 0.5] using a for loop
B = np.zeros(6)
for i in range(len(B)):
    B[i] = i/10
print(B)

# Create B = [0, 0.1, 0.2, 0.3, 0.4, 0.5] using linspace and arange
B = 0.1*np.linspace(0, 5, 6)
# or
B = np.linspace(0, 0.5, 6)
# or
B = 0.1*np.arange(0, 6)
```

###  With Random Numbers

See also [NumPy random documentation](https://docs.scipy.org/doc/numpy-1.15.1/reference/routines.random.html).

Sometimes one wants to use an array in which its values are based on a draw from a statistical distribution, such as a uniform or Gaussian ("normal") distribution.

#### Gaussian ("Normal")

`randn` and `random.normal`

To create a 100-element array with numbers drawn by selecting a random floating point value from a Gaussian ("normal") distribution with a mean of 1.0 and standard deviation of 1.0, use `randn`:

```python
A = np.random.randn(100)
print(np.mean(A)) # Should be close to 0.0
print(np.std(A)) # Should be close to 1.0
```

More generally, use `np.random.normal(mean, std, size=N)` to generate an array of size `N` with values drawn from a Gaussian with mean of `mean` and standard deviation of `std`.

```python
mu = 100
std = 10
n = 200
np.random.normal(mu, std, size=n)
```

Multidimensional arrays can also be created

```python
A = np.random.randn(3, 4)
print(A.shape) # (3, 4)
```

#### Uniform

`rand` and `randint`

To create a 100-element array with numbers drawn by selecting a random floating point in the half-open interval [0, 1.0), use `rand`:

```python
A = np.random.rand(100)
print(np.mean(A)) # Should be close to 0.5
```

`randint`
 
To create a 100-element array with numbers drawn by randomly selecting an integer in a specified range, use `randint`.

```python
A = np.random.randint(0, 101, (100, )) # Possible values are 0, 1, ..., 1000
print(np.mean(A)) # Should be close to 50.0
```

Multidimensional arrays can also be created

```python
A = np.random.rand(3, 4)
print(A.shape) # (3, 4)

A = np.random.randint(0, 101, (3, 4))
print(A.shape) # (3, 4)
```

The way in which the shape of the array is specified for `randint` differs from `rand` and `randn`. The following all create a $M\times N\times L$ array with random numbers

```python
M = 3
N = 4
L = 5
A = np.random.rand(M, N, L)
A = np.random.randn(M, N, L)
A = np.random.randint(0, 101, (M, N, L))
```

In the case of `randint`, the shape of the desired array is specified using a tuple.

## Accessing Elements

TODO: Cover indexing vs. slicing.

```python
import numpy as np
A = np.array([11,12,13])
x = A[[0,1]] # x is new array
y = A[0:2]   # y is reference to elements 0 and 1 of x

x[0] = 99
print(A)    # [11 12 13]
y[0] = 99
print(A)    # [99 12 13]
```

### 1-D

For 1-D NumPy `ndarray`s, the syntax is similar to that for lists

```python
import numpy as np
A = [11,12,13]
x = np.array(A)

print(A[0])
# 11
print(x[0])
# 11

print(A[0:2])
# [11, 12]
print(x[0:2])
# [11 12]
```

### 2-D

For 2-D and higher dimensions, NumPy uses a different syntax than that used for Python lists. To access element `i, j` of a NumPy `ndarray` `A`, use `A[i, j]`. This syntax will not work for a 2-D list.

```python
import numpy as np

# Create a 2-D NumPy ndarray
x = np.array([[11,12,13],[14,15,16]])
print(x)
#[[11 12 13]
# [14 15 16]]
print(x.shape) # (2, 3)

print(x[0,0]) # row 0, col 0
# 11

print(x[0,1]) # row 0, col 1
# 12

x[0,1] = 99
print(x)
#[[11 99 13]
# [14 15 16]]
```

A common programming pattern is to iterate over each element in a matrix and print out its value.

```python
import numpy as np
x = np.array([[11,12,13],[14,15,16]])
print(x)
#[[11 12 13]
# [14 15 16]]

print('i j x[i,j]') # print header
# x.shape = (2, 3), so
# x.shape[0] = 2
# x.shape[1] = 3
for i in range(x.shape[0]): # iterate over rows
    for j in range(x.shape[1]): # iterate over columns
        print("{0:d} {1:d} {2:d}".format(i, j, x[i,j]))
print(x)

# i j x[i,j]
# 0 0 11
# 0 1 99
# 0 2 13
# 1 0 14
# 1 1 15
# 1 2 16
```

## Modifying Elements

### 1-D

#### With Loop

The syntax for modifying a 1-D NumPy `ndarray`s is similar to that was used for lists:

```python
import numpy as np
t = np.zeros(5)
for i in range(5):
    t[i] = i
print(t) # [0. 1. 2. 3. 4.]
```

The above can be compared with the method that would be used to create and modify `t` using lists.

```python
# Create a list
t = []
for i in range(5):
    t.append(0)
print(t)
# [0, 0, 0, 0, 0]

# Modify an existing list
for i in range(5):
    t[i] = i
print(t)
# [0, 1, 2, 3, 4]
```

#### Without Loop

```
import numpy as np

a = np.array([1,2,3,4,5,6,7,8,9,10], dtype=np.float)

a[0:3] = 99 # Set value of elements 0, 1, 2 to 99
print(a)    # [99. 99. 99.  4.  5.  6.  7.  8.  9. 10.]

a[ a >= 99 ] = np.nan # Replace 99s with np.nan

print(a)    # [nan nan nan  4.  5.  6.  7.  8.  9. 10.]

print(np.nansum(a))
```

### 2-D

```
import numpy as np

A = np.array([[1,2,3],[4,5,6]], dtype=np.float)

print(A.size)   # 6
print(A.shape)  # (2, 3)

A[0,1:3] = 99   # Set values in row 0, columns 1 and 2 to 99

print(A)

# [[ 1. 99. 99.]
# [ 4.  5.  6.]]
```

## Finding Elements

An example of finding elements is

```python
import numpy as np
A = np.array([1,2,3,4,5])
idx = A < 3
print(idx)      # [True True False False False]
B = A[idx]
print(B)        # [1 2]
```

If only the number of elements in `A` that match the constraint is desired, any of the following can be used

```python
N = np.sum(idx)             # True is treated as 1, False as 0
N = len(idx[idx == True])
N = len(B)
```

The above is equivalent to the following

```python
import numpy as np
A = np.array([1,2,3,4,5])
idx = np.empty(np.shape(A), dtype=np.bool)
B = []
for i in range(A.size):
    if A[i] < 3:
        B.append(A[i])
        idx[i] = True
    else:
        idx[i] = False

B = np.array(B)

print(idx)      # [True True False False False]
print(B)        # [1 2]
print(len(B))   # 2
```

Alternatively, [`np.where`](https://numpy.org/doc/stable/reference/generated/numpy.where.html) can be used. The syntax is


`np.where(` _`condition`_, _`value if condition true`_, _`value if condition false`_)


The problem solved earlier using [`np.where`](https://numpy.org/doc/stable/reference/generated/numpy.where.html) is

```python
import numpy as np
A = np.array([1, 2, 3, 4, 5])
B = np.where( A < 3, 1, 0)
# In locations where A  < 3, B will have the value of 1
# In locations where A >= 3, B will have the value of 0
print(B)        # [1,1,0,0,0]
print(sum(B))   # 2
```

Compound conditions can be evaluated using [`np.logical_and()`](https://numpy.org/doc/stable/reference/generated/numpy.logical_and.html). For example, to find elements in `A` in the range `[2,4]`

```python
import numpy as np
A = np.array([1, 2, 3, 4, 5])
B = np.where(np.logical_and( A >= 2, A <= 4), 1, 0)
print(B) # [0 1 1 1 0]
```

To return the indices, use [`np.nonzero()`](https://numpy.org/doc/stable/reference/generated/numpy.nonzero.html), e.g.,

```python
import numpy as np
A = np.array([1, 2, 3, 4, 5])
B = np.asarray( A > 2).nonzero()[0]
print(B) # array([2, 3, 4])
```
