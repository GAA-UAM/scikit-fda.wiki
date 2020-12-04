## This is a guide to setup WPS linter in VSCode:

### 1. Installation
First of all, we need to make sure that [wemake-python-styleguide](https://wemake-python-stylegui.de/en/latest/ "wemake-python-styleguide") is installed:

```bash
$ conda activate
$ pip install --upgrade wemake-python-styleguide
```
Which installs flake8 and all the necessary plugins.

### 2. [Settings](https://code.visualstudio.com/docs/python/linting "Visual Studio Code")
Now, we need to make sure we have at least the following settings:

```js
{
    "python.linting.enabled": true,
    "python.linting.mypyEnabled": true,
    "python.linting.flake8Enabled": true,
    "python.pythonPath": "~/anaconda3/bin/python",
}
```