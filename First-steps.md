# First steps for scikit-fda developers

This documentation is intended to be useful for future developers of scikit-fda. Please read it carefully.

## Clone the repository

The first step is to clone the repository to your local machine. Go to your preferred directory for git projects (such as ~/git) and execute

```sh
git clone https://github.com/GAA-UAM/scikit-fda.git
```

## Install the project from source

You then need to change to the cloned directory and install the project using

```sh
cd scikit-fda
pip install -e .
```

Note the -e ([editable](https://pip.pypa.io/en/stable/topics/local-project-installs/#editable-installs)) option! This ensures that your changes are applied to the installed version, so that you don't need to reinstall it after every modification.