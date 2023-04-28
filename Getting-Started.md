## Python

You probably had to set some kind of Python IDE up for class. You will need to actually have Python installed (check this by opening up a terminal and typing `python --version` — this should work across Windows, Linux, and Mac). If you don’t get the version number back, you will have to go to [python.org](http://python.org/) and install Python 3.9.

## Django

The Django installation guide does a good job of walking you through this process. Go look at that here: [https://docs.djangoproject.com/en/4.2/intro/install/](https://docs.djangoproject.com/en/4.2/intro/install/) 

Note that before you do anything else, you will have to enter the command `cd LexiconSite` into the terminal to get into the right directory to run Django.

## Virtual Environment

Basics:

- “When you activate a virtual environment for your project, your project becomes its own self contained application, independent of the system installed Python and its modules” - [https://www.freecodecamp.org/news/how-to-setup-virtual-environments-in-python/](https://www.freecodecamp.org/news/how-to-setup-virtual-environments-in-python/)
    - Lets you keep the dependencies and libraries for your various projects separate from each other — ensures everything needed for a project is separated and contained, and everyone working on that project can have the same development environment
    - Note that the above link also has directions on activating a virtual environment from a Mac
    - Remember to include all the required libraries in a requirements.txt file

PyCharm comes bundled with a virtualenv tool. We will use that one.

- “For Python 3.3+ the built-in venv module is used, instead of the third-party virtualenv utility.” - [https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html)

Tutorial for initial set-up of a virtual environment on PyCharm: [https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html#python_create_virtual_env](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html#python_create_virtual_env)

Commands to run:

1.  `pip install virtualenv` (may have to do pip3)
2. If you are on MacOS:
    - `virtualenv -p `which python3.9` venv`
    
    If you are on Windows:
    
    - `virtualenv --python C:\Path\To\Python\python.exe venv`
3. You may have to do one or more of the following:
    - Follow step 4 of this instruction to get the interpreter set up in PyCharm: [https://www.freecodecamp.org/news/installing-multiple-python-versions-on-windows-using-virtualenv/](https://www.freecodecamp.org/news/installing-multiple-python-versions-on-windows-using-virtualenv/)
    - Close the IDE’s terminal and re-open it
4. If your terminal path includes “env” / “venv” somewhere in it, you’re in a virtual environment! Congrats :) It works :)
5. Run `pip install -r requirements.txt` (If you’re using VSCode, we just had to manually add packages to requirements.txt. Sorry.)

## Git

If you're here, you've obviously figured out something about GitHub. If you’ve taken CSC207, you should already have git set up and working. If not, follow along with a YouTube video on how to set up git.