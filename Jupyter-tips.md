# Installing Jupyter and Using Jupyter Notebooks on Ubuntu 18.04

## Create a New Virtual Environment

```
$pip install virtualenvwrapper
$mkvirtualenv -p python3 py3env 
$workon py3env
```

This will activate virtualenv
```
(py3env)$ 
```

Then install jupyter within the active virtualenv
```
(py3env)$ pip install jupyter
```

jupyter comes with ipykernel, but somehow you manage to get an error due to ipykernel, then for reference ipykernel package can be installed using:
```
(py3env)$ pip install ipykernel
```

## Create a New Jupyter Kernel

```
(py3env)$ python -m ipykernel install --user --name py2env --display-name **Python3 (py3env)**
```
then start Jupyter notebook (the venv need not be activated for this step)
```
(py3env)$ jupyter notebook
```
or
```
$ jupyter notebook
```

In the Jupyter notebook dropdown menu: **Kernel >> Change Kernel >> <list of kernels>** you should see **Python3 (py3env) kernel**.

## Installing Packages from Within the Notebook

Reference: https://jakevdp.github.io/blog/2017/12/05/installing-python-packages-from-jupyter/

Run this within a cell:
```
import sys
!{sys.executable} -m pip install seaborn
```
To see a list of installed packages:
```
!pip list
```
# Widgets

https://towardsdatascience.com/bring-your-jupyter-notebook-to-life-with-interactive-widgets-bc12e03f0916

# Displaying Multiple Images in a Cell

Use ipyplot
https://github.com/karolzak/ipyplot
