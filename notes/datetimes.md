# datetimes

If you get an error related to "utc datetime.timezone", remove `tzinfo=timezone.utc`. For example modify

```python
t1 = datetime(1970, 1, 1, 
              hour=0, minute=0, second=0, 
              microsecond=0, tzinfo=timezone.utc)
```

to be

```python
 t1 = datetime(1970, 1, 1, 
              hour=0, minute=0, second=0, 
              microsecond=0)
```

A `datetime` object is used to store dates and times. The `datetime` object methods allow a given `datetime` to be manipulated.

The advantage of using `datetime`s is

1. One can do math on them, e.g., find the number of days, hours, minutes, seconds between two dates.
2. A time that is stored as a `datetime` can be easily rendered in different ways, e.g., "2019-01-01" or "2019-001".
3. When a list of `datetime`s is passed to Matplotlib's plot function, it will automatically use date labels on the axes.

## Basic Usage

In the following a datetime object `t1` is created using the `datetime` function. The name of the module is `datetime` and one of the functions is `datetime` and the type of an object created by the function `datetime` is ... `datetime`.

```python
from datetime import datetime, timedelta, timezone

# Basic method for creating a datetime object
# Everything after the day (third argument) is optional
t1 = datetime(1970, 1, 1, 
              hour=0, minute=0, second=0, 
              microsecond=0, tzinfo=timezone.utc)

# Number of seconds since 1970-01-01 UTC
# (called the "POSIX Epoch")
print(t1.timestamp()) # 0.0

# Print timestamp in ISO 8601 format. 
# The +00:00 is the time zone offset.
print(t1.isoformat()) # 1970-01-01T00:00:00+00:00

t1 = datetime(1970, 1, 1, 
              hour=0, minute=30, second=0, 
              microsecond=0, tzinfo=timezone.utc)

# Number of seconds since 1970-01-01 UTC
print(t1.timestamp()) # 1800.0
```

I recommend always specifying the timezone as UTC unless you are dealing with local times. When all timezones are not UTC, you may run into surprises when the differences between two `datetimes`s is computed. See [https://docs.python.org/3/library/datetime.html].

## Creating Custom Time Strings

The `format` method used on strings has codes such as `d`, `f`, and `e` for representing a number as an integer, floating point number, or number in scientific notation. For example,

```python
print("{0:f}".format(1.1)) # 1.100000
```

Similarly, the method `strftime` has specifiers for specifying how a date and time should be displayed. See [https://www.programiz.com/python-programming/datetime/strftime] for a full list of specifiers.

```python
from datetime import datetime, timedelta, timezone

t1 = datetime(2019, 10, 23, 
              hour=1, minute=2, second=3, 
              microsecond=4, tzinfo=timezone.utc)

# Print timestamp using custom format
# See https://www.programiz.com/python-programming/datetime/strftime
# for list of codes
print(t1.strftime('%Y-%m-%d')) # 2019-10-23
print(t1.strftime('%m/%d/%Y')) # 10/23/2019
print(t1.strftime('%Y-%j'))    # 2019-296 (%j = day of year)
print(t1.strftime('%Y-%m-%d @ %H:%M:%S.%f')) # 2019-10-23 @ 01:02:03.000004
```

## Time Deltas

A `timedelta` object represents the difference between two `datetime`s.

`timedelta` objects can be created using the `timedelta` function, e.g.,

```python
from datetime import datetime, timedelta, timezone

# Create a timedelta object
dt = timedelta(days=1, seconds=0, microseconds=0)

# Print information
print(dt.days)            # 1
print(dt.seconds)         # 0
print(dt.microseconds)    # 0
print(dt.total_seconds()) # 86400.0
```

`timedelta` objects can be computed using two `datetime` objects, e.g.,

```python
from datetime import datetime, timedelta, timezone

t1 = datetime(2019, 10, 23, 
            hour=0, minute=0, second=0, 
            microsecond=0, tzinfo=timezone.utc)

t2 = datetime(2020, 10, 23, 
			hour=0, minute=0, second=23, 
			microsecond=0, tzinfo=timezone.utc)

dt = t2 - t1

# Print information
print(dt.days)            # 366
print(dt.seconds)         # 23
print(dt.microseconds)    # 0
print(dt.total_seconds()) # 31622423.0
```

A `timedelta` can be added or subtracted from a `datetime`.

```python
from datetime import datetime, timedelta, timezone

# Create a base datetime
t1 = datetime(2019, 10, 23, 
			hour=0, minute=0, second=0, 
			microsecond=0, tzinfo=timezone.utc)

print(t1.isoformat()) # 2019-10-23T00:00:00+00:00

dt = timedelta(days=1, seconds=44, microseconds=0)

# Add an increment to base datetime
t2 = t1 + dt
print(t2.isoformat()) # 2019-10-24T00:00:44+00:00
```

## Creating a list of `datetimes`

Create a list with 10 datetime objects with a spacing of 1 day.

```python
from datetime import datetime, timedelta, timezone

t1 = datetime(2019, 10, 23, 
			hour=0, minute=0, second=0, 
			microsecond=0, tzinfo=timezone.utc)

# Create a list with 10 datetime objects with a spacing of 1 day
dt = timedelta(days=1)
T = []
for i in range(10):
    t = t1 + i*dt
    T.append(t)
    # Display what was appended in string format
    ts = t.isoformat()
    print(ts)
print(T)
'''
2019-10-23T00:00:00+00:00
2019-10-24T00:00:00+00:00
2019-10-25T00:00:00+00:00
2019-10-26T00:00:00+00:00
2019-10-27T00:00:00+00:00
2019-10-28T00:00:00+00:00
2019-10-29T00:00:00+00:00
2019-10-30T00:00:00+00:00
2019-10-31T00:00:00+00:00
2019-11-01T00:00:00+00:00
[datetime.datetime(2019, 10, 23, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 10, 24, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 10, 25, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 10, 26, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 10, 27, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 10, 28, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 10, 29, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 10, 30, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 10, 31, 0, 0, tzinfo=datetime.timezone.utc),
 datetime.datetime(2019, 11, 1, 0, 0, tzinfo=datetime.timezone.utc)]
'''
```

In the previous example, we used `range(10)`. A more likely use-case is that a start and stop `datetime` will be known, in which case the argument to `range` is better calculated from the difference between the start and stop `datetime`s.

```python
from datetime import datetime, timedelta, timezone

to = datetime(2015, 1, 12, tzinfo=timezone.utc)
tf = datetime(2015, 2, 13, tzinfo=timezone.utc)
dt_span = tf - to
dt = timedelta(days=1)
T = []
for i in range(dt_span.days):
    t = to + i*dt
    T.append(t)
    # Display what was added in string format
    ts = t.isoformat()
    print(ts)
"""
2015-01-12T00:00:00
2015-01-13T00:00:00
2015-01-14T00:00:00
2015-01-15T00:00:00
...
2015-02-08T00:00:00
2015-02-09T00:00:00
2015-02-10T00:00:00
2015-02-11T00:00:00
2015-02-12T00:00:00
"""
```

## Matplotlib and `datetimes`

Matplotlib will label any axis with `datetime` objects using a formatted string.

```python
from datetime import datetime, timedelta, timezone

to = datetime(2015, 1, 12, tzinfo=timezone.utc)
dt = timedelta(days=1)
T = []
y = []
for i in range(10):
    t = to + i*dt
    T.append(t)
    y.append(i)
    
from matplotlib import pyplot as plt
plt.plot(T, y, '.')
```

Matplotlib is often not good at choosing how to label a time axis. Typically one needs to search for examples of how to modify them, e.g., [https://matplotlib.org/3.1.1/gallery/recipes/common_date_problems.html] or use a library that adds functionality to Matplotlib such as [Seaborn](https://matplotlib.org/3.1.1/gallery/recipes common_date_problems.html) or [Bokeh](https://bokeh.org/).

## Parsing Custom Time Strings

Quite often, one will have a list of time strings that need to be converted into a `datetime` object. The `datetime` module does not know how to do this unless the string is in the standard ISO 8601 format. However, most date and time strings you will encounter are not in this standard format. (The Pandas library has a function that can guess the format.)

```python
from datetime import datetime

# Date given in Year-DOY (DOY = day of year, aka "Julian Day")
# This is a common format in astronomy-related data
t1 = datetime.strptime('1999-004', '%Y-%j')
print(t1.isoformat()) # 1999-01-04T00:00:00

# String in standard US format
t1 = datetime.strptime('10/31/2019', '%m/%d/%Y')
print(t1.isoformat()) # 2019-10-31T00:00:00

# Same date as above but in format used in other parts of the world
t1 = datetime.strptime('31/10/2019', '%m/%d/%Y')
print(t1.isoformat()) # 2019-10-31T00:00:00
```

Convert a list of date and time strings to a list of `datetime` objects.

```python
from datetime import datetime

T_strings = ['1999-001', '1999-002', '1999-003']
T_objects = []
for ts in T_strings:
    t = datetime.strptime(ts, '%Y-%j')
    T_objects.append(t)
    print(t.isoformat())
"""
1999-01-01T00:00:00
1999-01-02T00:00:00
1999-01-03T00:00:00
"""
```
