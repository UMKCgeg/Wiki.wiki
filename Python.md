Learning how to code in Python is a really great skill that will prove very useful.

If we want, we can put code straight in the wiki, and it will look okay!

```python
import astropy
import matplotlib.pyplot as plt
import numpy as np

xs = np.arange(0, 20, 0.5)
y1 = xs**2

y2 = []
for x in xs:
    if x%2 == 0:
        y2.append(x**3)
    else:
        y2.append(x**4)

y3 = [3*x for x in xs]

plt.plot(xs, y1)
plt.plot(xs, y2)
plt.plot(xs, y3)

```

# Useful Links
* [Python Tutorial](https://github.com/gillenbrown/PythonTutorial): This repository contains some python tutorials focused on astronomy specific stuff. It covers Jupyter notebooks, plotting in Python, and eventually astropy tables, which are a very useful data table format.
* [Astro Utilities](https://github.com/gillenbrown/astro_utilities): A Python library that has many useful astronomy related functions and classes that may not be found in other packages. There are a lot of simple things that are pretty simple to do, but having them already done is a time saver.
* [Prettyplot](https://github.com/gillenbrown/prettyplot): A Python library that acts as a wrapper to matplotlib to make Python plotting nicer and easier.

