# Required Software

- [Python 3.11+](https://www.python.org/downloads/)
- A code editor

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