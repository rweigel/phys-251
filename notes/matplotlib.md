# Matplotlib

Matplotlib is the most commonly used Python plotting package. There are many other Python packages for plotting and many of them build on the basic functionality of Matplotlib (e.g., Seaborn and Bokeh).

## References

* http://matplotlib.org/users/beginner.html
* http://matplotlib.org/api/pyplot_api.html#matplotlib.pyplot.legend
* https://github.com/matplotlib/cheatsheets/blob/master/cheatsheets.pdf
* https://github.com/matplotlib/cheatsheets/blob/master/handout-beginner.pdf

## Importing Matplotlib

The start of any Python program where Matplotlib plot commands are used must start with

```python
import matplotlib.pyplot as plt
```

where the only optional part is `plt`, which declares the namespace of all Matplotlib methods.  All calls to Matplotlib plotting methods must be prefixed by `plt.`. (Sometimes authors will use `mpl` instead of `plt`.)

## Plotting List elements

In Python, line plots are created using the `plot` function prefixed by the module declared in the import command (here I am using `plt`).

```python
import matplotlib.pyplot as plt
y = [1 , 4, 16, 32] # Create list
plt.plot(y) # Plot list. x-values assumed to be [0, 1, 2, 3]
plt.show()  # Optional when using IPython interpreter
```

Note that if this script is called from the command line, no plot will be shown unless `show()` is called. Also note that when using the IPython interpreter, you can have the plots show up in a separate window by executing the command `%matplotlib qt`. To have the plots show up in the IPython console, enter `%matplotlib inline`. These are not regular Python commands - only IPython will understand them.

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_I.py.png" width="500px"/>

The `plt.plot(y)` command caused a plot of the elements of `y` to be shown with the values in `y` on the y-axis.  The x-axis values were assumed to be `[0, 1, 2, 3]`.  The above commands are equivalent to 

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
x = [0, 1, 2, 3]
plt.plot(x, y)
plt.show()
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_I.py.png" width="500px"/>

`plot` method.

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
x = [10, 20 , 30, 40]
plt.plot(x, y)
plt.show()
```

## Annotation

To add a grid, use `grid()` after the plot command. To add axis labels and a title, use `xlabel`, `ylabel`, and `title`

```python
import matplotlib.pylab as plt
y = [1, 4, 16, 32]
x = [1, 2, 3, 4]
plt.plot(x, y)
plt.grid()
plt.xlabel('Time [seconds]');
plt.ylabel('Height [meters]');
plt.title('Experiment 1 results');
plt.show()
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_IV.py.png" width="500px"/>

Matplotlib labels can be specified using TeX strings (this may code may not work, most likely due to a needed package not being installed -- do a web search on the error message to figure out how to install the missing package). For example

```python
# See above if this results in an error message.
import matplotlib.pylab as plt
y = [1, 4, 16, 32]
x = [1, 2, 3, 4]
plt.plot(x, y)
plt.grid()
plt.xlabel('Time [seconds]');
plt.ylabel('Height [meters]');
plt.title(r'$\mathbf{A}=3\hat{\mathbf{x}} + 4\hat{\mathbf{y}}; E=mc^2$')
plt.show()
```

See [Matplotlib Gallery](https://matplotlib.org/3.1.0/gallery/text_labels_and_annotations/tex_demo.html) for additional information.

## Line Color

A line color may be specified when calling the `plot` function. This set of commands will create a red line. Enter `help(plt.plot)` on the command line to see a table of all possible color abbreviations.

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
plt.plot(y, 'r')       # Red line; 'g' would produce green line
plt.plot(y, color='r') # Same result using alternative syntax
plt.show()
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_V.py.png" width="500px"/>

Colors that do not have an associated abbreviation may be used by specifying a list of red, green, and blue intensity values. This set of commands will create a gray line.

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
# 100% red intensity, 0% green, 0% blue
plt.plot(y, color=[1, 0, 0]) 
# Mixture of 50% red intensity, 50% green, and 50% blue
plt.plot(y, color=[0.5, 0.5, 0.5]) 
plt.show()
```

To find a special color, I usually do a search on, e.g., "rgb values for periwinkle". Doing this, I find
`RGB: 204, 204, 255`, which is translated to intensity fractions by dividing each number by `255`, so I would use `color=[204/255, 204/255, 255/255]`.

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_VI.py.png" width="500px"/>

## Line Style

By default, the points in `y` are connected with solid lines. Line style options are
`solid`, `dashed`, `dashdot`, `dotted` or their corresponding short-hand strings of `-`, `:`, `-.`, `--` can also be used.

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
plt.plot(y, '-', linewidth=5)
# or
plt.plot(y, linestyle='solid', linewidth=5) 
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_X.py.png" width="500px"/>

## Marker Style

Instead of drawing connected lines, markers can be drawn at points. See `help(plt.plot)` for a table of possible markers.

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32];
plt.plot(y, '*') # Stars
#plt.plot(y, 'o') # Circles
plt.show()
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_VII.py.png"></img>

Marker colors may be specified using the same syntax as the line color

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
plt.plot(y, '*', color=[0.5, 0.5, 0.5]) # Gray stars
plt.show()
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_VIII.py.png"></img>

The marker size may be specified using `markersize` keyword

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
plt.plot(y, '*', markersize=10)
plt.show()
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_IX.py.png"></img>

## Style Combinations

Multiple styles may be specified.  For example, to create a red solid line, use `r-`

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
plt.plot(y, 'r-', linewidth=3)
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_XII.py.png"></img>

To create a red solid line that connects points in `y` and to show stars at the points, use `r*-`

```python
import matplotlib.pyplot as plt
y = [1, 4, 16, 32]
plt.plot(y, 'r*-', linewidth=3, markersize=10)
# or (a bit easier to read)
plt.plot(y, color='r', linestyle='solid', 
         marker='*', linewidth=3, markersize=10)
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_XIII.py.png"></img>

## Multiple lines and legends

To create a legend, use `legend`:

```python
import matplotlib.pyplot as plt
A = [1.0, 4.0, 16.0, 32.0]
B = [1.1, 4.4, 16.9, 32.9]
l1, = plt.plot(A, 'b')
l2, = plt.plot(B, 'r')
plt.legend(['A', 'B'])
plt.show()
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_XV.py.png"></img>

To set the legend location, use the `loc` keyword. See `help(plt.legend)` or https://matplotlib.org/users/legend_guide.html for other options:

```python
import matplotlib.pyplot as plt
A = [1, 4, 16, 32]
B = [1.1, 4.4, 16.9, 32.9]
l1, = plt.plot(A, 'b')
l2, = plt.plot(B, 'r')
plt.legend(['A', 'B'], loc='upper left')
plt.show()
```

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_XVI.py.png"></img>

## Axis Tick Numbers

In the previous example, Matplotlib chose to label the values in 0.5 increments.  This is not a good default for the plotted list - all of the x-values are integers. Use `xticks` and `yticks` to specify the tick labels to show.

```python
import matplotlib.pyplot as plt
A = [1, 4, 16, 32]
plt.plot(A, 'r*-', linewidth=3, markersize=10)
plt.xticks([0,1,2,3])
plt.show()
```

To modify the y-position labels, use `yticks` instead of `xticks`.

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_XVII.py.png"></img>

## Axis Limits

In the previous examples, only part of the first and last markers were shown. To expand the axis limits so the full markers are shown, use `plt.xlim()`

```python
import matplotlib.pyplot as plt
A = [1, 4, 16, 32]
plt.plot(A, 'r*-', linewidth=3, markersize=10)
plt.xticks([0, 1, 2, 3])
plt.xlim([-0.1, 3.1])
plt.show()
```

To modify the y-axis limits, use `ylim`.

<img src="https://raw.githubusercontent.com/rweigel/computingforscientists/master/Plotting_1D/figures/Plotting_1D_XVIII.py.png"></img>

## `imshow`

The following program demonstrates how a matrix can be plotted.

```python
#from matplotlib import cm
import numpy as np

# Create matrix to plot
z = np.array([[0, 1], [2, 3]])
print(z)

# Open a new figure
plt.figure()

# Create a colormap with 4 colors from white to black.
cmap = plt.get_cmap('Greys', 4)

# Plot the matrix z
im = plt.imshow(z, cmap=cmap)

# Set labels
plt.xlabel('column')
plt.ylabel('row')

# Set x- an y-ticks to be integers
plt.gca().set_xticks([0, 1])
plt.gca().set_yticks([0, 1])

# Show colorbar
cb = plt.colorbar()

# Set colorbar axis label
#cb.set_label('z') # Next to colorbar axis numbers
cb.ax.set_title('z') # Top of colorbar

# Set colorbar limits so colors are centered on integers
plt.clim(-0.5, 3.5)

# Set colorbar ticks
#cb.set_ticks([0, 1])

# dpi=300 (dots per inch) saves a higher resolution image than the default
# bbox_inches='tight' removes extra whitespace surrounding plot
plt.savefig('HW11_3_imshow.png', dpi=300, bbox_inches='tight')
```
