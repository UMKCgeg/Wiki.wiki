Python is an easy to learn programming language that is very useful for astronomy.

# Writing/Running code

Python is installed on all the GEG machines, so you shouldn't have to do anything to get Python set up. 

There are several ways to run Python code. The simplest way is in just in the command line. Just type `python` in the command line, and you'll get the Python interpreter. Here you can experiment and try things out. The GEG machines have IPython, which is a souped-up version of the interpreter. Call `ipython` to access this. To exit both IPython and the regular Python interpreter, call `exit()`. 

While the interpreter is a good way to mess around and try things, you'll probably want to write a script at some point. Write your code in your text editor of choice, and save the file with a `.py` extension. Then from the terminal, call `python your_script.py`. This will run it. 

Some people like to have more than just a text editor to edit their code. IDEs (Interactive Development Environments) provide many tools to make writing your code easier. Good autocomplete, a debugger, the ability to run code from within the application, and the ability to easily refactor code are some reasons to consider an IDE. [PyCharm](https://www.jetbrains.com/pycharm/) is one of the most powerful IDEs out there, and is widely used. It's fantastic. There is a free version. [Spyder](https://pythonhosted.org/spyder/index.html) is another one, targeted specifically at scientific Python.

Another option that's gaining popularity is the Jupyter notebook. This unorthodox format combines text, code, plots, and anything you can imagine into one file. They allow the ease of interactive mode with the convenience of having all the code saved in a file. They are particularly useful for data exploration or testing things. For many GEG members, much of their Python is done in notebooks. The [Python Tutorial](https://github.com/gillenbrown/PythonTutorial) (also linked below) contains an intro to Jupyter notebooks, among other things. 

## Making a Python script executable

If you want to make an executable out of your Python script, you can. This will allow you to call `yourscript.py` from the command line rather than `python yourscript.py`. This doesn't sound like a big deal, but can be nice if you have created a self-contained tool that would be useful to run from the command line with minimum hassle for the user. Note that you also don't even need the `.py` extension if you make your file executable.

To do this, add this line at the very beginning of your file: 

```python
#! /usr/bin/env python
```

The comment is needed. This tells the machine where to look for the Python version to run the code is. 

Then you'll need to change the permissions of your file to be executable. One way to do this is with `chmod 755 yourscript.py` from the command line. That does it! Your script is now executable. 

When you have a Python script like this, there are some best practices to be aware of. [Read this for more info.](http://stackoverflow.com/questions/419163/what-does-if-name-main-do) The recommendations here aren't absolutely necessary, but may be helpful in some circumstances. 

# Python Package Management

Installing and managing Python packages is very important, but can be really difficult with Python. See the [[Python Package Management]] page for more info.

# Python Tutorials
Members of the GEG have written some introductory Python tutorials that are hosted [here](https://github.com/gillenbrown/PythonTutorial). These assume some knowledge of Python, but introduce Jupyter notebooks and Python plotting, and will be expanded in the future. 

There are also [Astropy Tutorials](http://www.astrobetter.com/astropy-tutorials-learn-how-to-do-common-astro-tasks-with-astropy-and-python/) on AstroBetter than introduce some useful things Astropy can do.

# Other Python related pages
* [[Source Extractor from within Python]]: How to write a wrapper for Source Extractor
* [[EzGal]]: How to use Stellar Population Synthesis Models
* [[PyRAF]]: A wrapper for IRAF in Python
* [[Publicizing Your Code]]: Has info on how to make your Python code easily accessible to others with `pip`.

# Python scripts uploaded
This section lists the scripts that have been uploaded to this wiki.
* [center.ipynb](https://github.com/UMKCgeg/Wiki/blob/master/python_code/center.ipynb): This Notebook shows how to find the center of an overdensity using only a catalog. 

# Other Useful Links
* [Sinistra](http://sinistra.readthedocs.org/): A Python library that has many useful astronomy related functions and classes that may not be found in other packages. There are a lot of simple things that are pretty simple to do, but having them already done is a time saver.
* [Betterplotlib](http://betterplotlib.readthedocs.org/): A Python library that acts as a wrapper to matplotlib to make Python plotting nicer and easier.