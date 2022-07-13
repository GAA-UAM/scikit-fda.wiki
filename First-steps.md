# First steps for scikit-fda developers

This documentation is intended to be useful for future developers of scikit-fda. Please read it carefully.

## Clone the repository

The first step is to clone the repository to your local machine. Go to your preferred directory for git projects (such as ~/git) and execute

```sh
git clone https://github.com/GAA-UAM/scikit-fda.git
```

## Setup Python

You should install a Python distribution different from the one used by your system programs, in order not to disturb them.
A good option is [Miniconda](https://docs.conda.io/en/latest/miniconda.html), a minimal Conda installation.
If you plan to work on several Python projects, it is also advisable to use different [environments](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) for each of them.

## Install the project from source

You then need to change to the cloned directory and install the project using
```sh
cd scikit-fda
pip install -e .
```

Note the -e ([editable](https://pip.pypa.io/en/stable/topics/local-project-installs/#editable-installs)) option! This ensures that your changes are applied to the installed version, so that you don't need to reinstall it after every modification.

## Execute tests locally

To ensure that everything works properly, you need to execute the test suite.
First install [Pytest](https://docs.pytest.org/) using
```sh
pip install pytest
```
and then inside the clone directory execute
```sh
pytest
```

## Install and configure your IDE

It is recommended to use an IDE for your development.