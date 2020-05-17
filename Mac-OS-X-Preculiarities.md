### pyenv install doesn't work with homebrew installed tcl-tk <br>

Solution: <br>
See [https://github.com/pyenv/pyenv/issues/1375#issuecomment-524280004](https://github.com/pyenv/pyenv/issues/1375#issuecomment-524280004)

***


### matplotlib error in python virtual environment: <br>
> Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the other backends.

Solution:
* `pip matplotlib`
* `nano ~/.matplotlib/matplotlibrc`
* Insert `backend: TkAgg`
* Save and exit <br>

See [https://stackoverflow.com/questions/21784641/installation-issue-with-matplotlib-python](https://stackoverflow.com/questions/21784641/installation-issue-with-matplotlib-python)

***


### cpprb pip installation error: <br>
Solution: <br>
See [https://github.com/keiohta/tf2rl/issues/75](https://github.com/keiohta/tf2rl/issues/75)
