This is a guide to setup wemake-python-styleguide linter in Visual Studio Code:

### 1. Installation.
First of all, we need to install [wemake-python-styleguide](https://wemake-python-stylegui.de/en/latest/ "wemake-python-styleguide"):

```bash
$ conda activate
$ pip install wemake-python-styleguide
```
This installs flake8 and all the necessary plugins.

### 2. Settings.
Now, we need to make sure we have the following settings in the settings file:

```js
"python.linting.enabled": true,
"python.linting.mypyEnabled": true,
"python.linting.flake8Enabled": true,
"python.pythonPath": "~/anaconda3/bin/python",
```
To personalize this further, read more about VSCode [linting](https://code.visualstudio.com/docs/python/linting).

You will need to choose whether you want user or workspace [settings](https://code.visualstudio.com/docs/getstarted/settings).

### 3. Results.

If everything was done correctly, one should be able to see all problems in VSCode divided into **errors**: 🔴, **warnings**: ⚠️, and **infos**: 🔵:

![](https://github.com/GAA-UAM/scikit-fda/blob/feature/linting/linting.png)

### 4. Notes.

* This will take into account the custom settings found in `setup.cfg`
