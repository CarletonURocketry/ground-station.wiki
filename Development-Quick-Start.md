# Required Software

- [Python 3.11+](https://www.python.org/downloads/)
- A code editor
- [CP210x USB to UART Driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads)

# Development Environment Setup

- Clone the project repository onto your computer using `git clone https://github.com/CarletonURocketry/ground-station.git`
- Navigate to the directory using `cd ground-station`
- Create a new Python virtual environment:
  - First run `pip install venv` if you do not already have `venv` installed
  - Then run `py -m venv venv` in order to create a new virtual environment
- Active your virtual environment using `./venv/scripts/activate`
- Install the project dependencies using `pip install -r requirements.txt`

You now have a working virtual environment. To exit the environment at any time, use the command `deactivate` in your
terminal.

## Using the Virtual Environment in your IDE

You can also link your editor to use the virtual environment when developing on this project:

- [VSCode](https://code.visualstudio.com/docs/python/environments#_working-with-python-interpreters)
- [PyCharm](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html)
- Neovim: Follow the terminal steps to activate your `venv`, and then run `nvim` once the environment is active.

# Contributing Code

In order to contribute code to this project, you will need to read through the [contribution guidelines][contrib-g].

[contrib-g]: https://github.com/CarletonURocketry/ground-station/blob/main/CONTRIBUTING.md

# Workflows

## Flake8

[Flake8](https://flake8.pycqa.org/en/latest/) is a Python linter that checks for unused variables, imports, good code 
style, etc. Flake8 should already be installed on your machine in the repository's virtual environment, as it's included
in the `requirements.txt` file.

In order to run Flake8 linting in your branch/fork before making a PR, you will need to open the repository directory in
your terminal with the virtual environment activated. Then simply execute the command `flake8 .`. If this doesn't work,
you can also try `python -m flake8 .`.

## Black

[Black](https://black.readthedocs.io/en/stable/) is an opinionated code formatter that is used to keep the codebase 
nicely formatted in one consistent style. It is also in `requirements.txt` and should be installed in your virtual
environment.

In order to run black and format your code, you can open the repository directory in your terminal, activate your 
virtual environment and run `black .`. If that does not work, you can alternatively run `py -m black .`. It is 
recommended you install a Black formatter plugin for your IDE (or otherwise configure your IDE to run Black on save) to
save you time.

## Pyright

[Pyright](https://github.com/microsoft/pyright) is a static type checker for Python. Since Python is a dynamically typed
language (variables do not need to know their types until the program is run), many type errors can arise from not 
knowing the type of function parameters, variables or class members.

This repository uses strict Pyright rules to ensure that no type errors are possible before the code is run. Pyright 
also enforces some other small nuances, like not changing constant variables (variables in ALL CAPS), ensuring the first
parameter to class methods is named 'cls', etc.

In order to run Pyright on your changes, you can open the repository directory in your terminal, activate your virtual 
environment and run `pyright .`. Alternatively, you can run `py -m pyright .`. You may need to install [Node.js][node]
for Pyright to work as expected, since it's a JavaScript application.

[node]: https://nodejs.org/en/download

## Pytest

[Pytest](https://docs.pytest.org/en/7.4.x/) is a testing library for Python that allows us to write low-boilerplate 
tests for our project's code. In order for a pull request to be merged, all tests must pass. You are also expected to
write additional tests if your PR will add an additional feature/additional functionality.

In order to ensure that all tests are passing before opening a pull request, you should open the project directory in
your terminal, activate the virtual environment and run `pytest`. If that doesn't work, run `py -m pytest`. You should
see full passes in the test results/console output.

If not all tests are passing, look at the errors that occurred and see if you can determine what changes caused the test
to fail. You should resolve all errors to get a full pass before opening a pull request (unless there is some 
exceptional scenario where a test is deprecated, etc., in which case you can remove the test).