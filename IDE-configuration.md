This is a guide to setup your IDE to use the tools necessary for scikit-fda development.

# 1. Installation.
First of all, we need to install [mypy](http://mypy-lang.org/) and [wemake-python-styleguide](https://wemake-python-stylegui.de/en/latest/ "wemake-python-styleguide"):

```bash
$ conda activate <my_environment>
$ pip install mypy wemake-python-styleguide
```
This installs mypy, flake8 and all the necessary plugins.

# 2. IDE settings.

This includes the IDE-specific configuration.
Go to the subsection that correspond with your IDE.

## VSCode

We need to make sure we have the following in the [settings](https://code.visualstudio.com/docs/getstarted/settings) file:

```js
"python.linting.enabled": true,
"python.linting.mypyEnabled": true,
"python.linting.flake8Enabled": true,
"python.pythonPath": "~/anaconda3/bin/python",
```
To personalize this further, read more about VSCode [linting](https://code.visualstudio.com/docs/python/linting).

If everything was done correctly, one should be able to see all of the problems in VSCode divided into **errors** 🔴, **warnings** ⚠️, and **infos** 🔵:

![](https://github.com/GAA-UAM/scikit-fda/blob/develop/linting.png)

# 3. Notes.

* The common settings for the plugins are in `setup.cfg`.
You should not modify that file without approval, as these settings are enforced for all developers.
