```mdextension
Title: Data Types
```

In Python, variables are assigned the values of other variables or the result of calculations involving other variables and values.

```Python
a = 1
b = 2
c = a + 33
```

The numeric data types in Python are `int`, `float`, `long`, and `complex`. The type of a value or variable determines:

1. how the value is stored internally as a bit pattern and
2. the limits on the values a variable may take.

Python is unusual in that for most programming languages, the `int` type has a limit of values that can be represented (e.g., `-2147483648` to `2147483647`). In Python, there is no limit, so one can compute  `2147483647*2147483647` and get an answer. In most languages, this statement would generate an error message.

The limits on `float` values are
* max/min: `+/- 1.7976931348623157e+308`
* nearest zero: `+/- 2.2250738585072014e-308`
* [epsilon](http://nm.mathforcollege.com/blog/machine_epsilon.pdf) (smallest number such that 1+epsilon > 1): `2.2204460492503131e-16`

(The above information can be obtained using the commands `import sys; sys.float_info`.)

To test the limits, consider

```Python
2*1.7976931348623157e+308   # inf
1.0 + 2.220446049250313e-16 # 1.0000000000000002
1.0 + 2.220446049250313e-17 # 1.0
```

**See also**:

* Moler's lecture notes on [floating point](http://pages.cs.wisc.edu/~smoler/x86text/lect.notes/arith.flpt.html) and [integer](http://pages.cs.wisc.edu/~smoler/x86text/lect.notes/arith.int.html) arithmetic
* [What every computer scientist should know about floating-point arithmetic](https://www.itu.dk/~sestoft/bachelor/IEEE754_article.pdf)
* [Python 3 documentation on floating point numbers](https://docs.python.org/3/tutorial/floatingpoint.html)
