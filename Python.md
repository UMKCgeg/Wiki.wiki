Python is an easy to learn programming language that is very useful for astronomy.

# Writing/Running code

Python is installed on all the GEG machines, so you shouldn't have to do anything to get Python set up. 

There are several ways to run Python code. The simplest way is in just in the command line. Just type `python` in the command line, and you'll get the Python interpreter. Here you can experiment and try things out. The GEG machines have IPython, which is a souped-up version of the interpreter. Call `ipython` to access this. To exit both IPython and the regular Python interpreter, call `exit()`. 

While the interpreter is a good way to mess around and try things, you'll probably want to write a script at some point. Write your code in your text editor of choice, and save the file with a `.py` extension. Then from the terminal, call `python your_script.py`. This will run it. 

Some people like to have more than just a text editor to edit their code. IDEs (Interactive Development Environments) provide many tools to make writing your code easier. Good autocomplete, a debugger, the ability to run code from within the application, and the ability to easily refactor code are some reasons to consider an IDE. [PyCharm](https://www.jetbrains.com/pycharm/) is one of the most powerful IDEs out there, and is widely used. It's fantastic. There is a free version. [Spyder](https://pythonhosted.org/spyder/index.html) is another one, targeted specifically at scientific Python.

Another option that's gaining popularity is the Jupyter notebook. This unorthodox format combines text, code, plots, and anything you can imagine into one file. They allow the ease of interactive mode with the convenience of having all the code saved in a file. They are particularly useful for data exploration or testing things. For many GEG members, much of their Python is done in notebooks. The [Python Tutorial](https://github.com/gillenbrown/PythonTutorial) (also linked below) contains an intro to Jupyter notebooks, among other things. 

## Making a Python script executable

If you want to make an executable out of your Python script, you can. This will allow you to call `yourscript.py` from the command line rather than `python yourscript.py`. This doesn't sound like a big deal, but can be nice if you have created a self-contained tool that would be useful to run from the command line. Note that you also don't even need the `.py` extension if you make your file executable.

To do this, add this line at the very beginning of your file: 

```python
#! /usr/bin/env python
```

The comment is needed. This tells the machine where to look for the Python version to run the code is. 

Then you'll need to change the permissions of your file to be executable. One way to do this is with `chmod 755 yourscript.py` from the command line. That does it! Your script is now executable. 

When writing Python scripts like this, best practice is to format your file like so:

```python
def main():
    # your code here

if __name__ == "__main__":
    main()
```

rather than having all your code outside of any function. This is to allow the file to be imported elsewhere. If you don't put things in the main, then it will run whenever the code is executed. It's not a huge deal, but it something to be aware of. [There's more info on this here.](http://stackoverflow.com/questions/419163/what-does-if-name-main-do)

# Useful Links
* [Python Tutorial](https://github.com/gillenbrown/PythonTutorial): This repository contains some python tutorials focused on astronomy specific stuff. It covers Jupyter notebooks, plotting in Python, and eventually astropy tables, which are a very useful data table format. It does assume some knowledge of basic Python.
* [Sinistra](https://github.com/gillenbrown/sinistra): A Python library that has many useful astronomy related functions and classes that may not be found in other packages. There are a lot of simple things that are pretty simple to do, but having them already done is a time saver.
* [Betterplotlib](https://github.com/gillenbrown/betterplotlib): A Python library that acts as a wrapper to matplotlib to make Python plotting nicer and easier.

# Running SExtractor from Python (under construction)

# ezgal  (under construction)