## Prerequisites and opening VS Code
* Open terminal emulator 
* Switch to your bark-ml repository clone: 
  * `cd <path-to-your-bark-ml-clone>`
* Assure you have the virtual environment setup as in the [bark installation](https://github.com/bark-simulator/bark/blob/master/docs/source/installation.md) guide
* Activate the virtual environment:
  * `source dev_into.sh`
* Build bark using bazel with debug support: 
  * `bazel build //... --compilation_mode=dbg`
* Open VS Code from terminal (from still inside the bark-ml repository clone):
  * `code .`
* You can now close the terminal

***

## Create a _launch.json_ file
VS Code stores the run configurations in a **.vscode/launch.json** file. If there is already a **.vscode/launch.json** file, you can skip this section

* Open the run menu by clicking on the triangle in the left side bar to open the run menu (Ctrl+Shift+D)
* Create a new **launch.json** file for the run configurations by clicking on **create a launch.json file**
* Select **Python file** for the type of debug configuration

  ![Create a new launch.json for the run configurations](https://github.com/GAIL-4-BARK/bark-ml/blob/gail-4-bark/wiki/docs/create_launch_json.gif)

***

# Generate launch configuration script usage

**For in depth information see below.**

I made a script to generate launch configurations. The script generates a finished config for the python file you specify, so you don't have to care anymore.

Just copy & paste the output of the script into the **launch.json** and run the specified file via VS Code.

```
# Generic version with placeholder tags
bazel run //utils/python:generate_launch_configuration

# E.g. for the file 'examples/tfa.py'
# Watch out for the double -- -- in the middle
bazel run //utils/python:generate_launch_configuration -- --script_path="examples/tfa.py"
```
***
***
***

# In depth explanation

## Add a run configuration for a python file
The following template is inserted into the **.vscode/launch.json** file. If there exists no **.vscode/launch.json** file see the previous section.  

To create a new _run configuration_ for a python file that you want to debug (for an example see the next section):

* Copy the following template into the _configurations_ section of the **launch.json** file
* Replace the parts in `<ANGLE-BRACKETS>` with your specific needs

```
{
    "name": "Python: <ADD-PYTHON-EXECUTABLE-PATH-WITHOUT-.PY>",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}/<ADD-PYTHON-EXECUTABLE-PATH-WITHOUT-.PY>.py",
    "console": "integratedTerminal",
    "env": {
         "PYTHONPATH": "${workspaceFolder}/bazel-bark-ml/bark_ml/commons/:${workspaceFolder}/bazel-bin/<ADD-PYTHON-EXECUTABLE-PATH-WITHOUT-.PY>.runfiles/:${workspaceFolder}/bazel-bin/<ADD-PYTHON-EXECUTABLE-PATH-WITHOUT-.PY>.runfiles/bark_project/:${workspaceFolder}/bazel-bin/<ADD-PYTHON-EXECUTABLE-PATH-WITHOUT-.PY>.runfiles/bark_project/python/:${workspaceFolder}/bazel-bin/<ADD-PYTHON-EXECUTABLE-PATH-WITHOUT-.PY>.runfiles/bark_ml/:${workspaceFolder}/bazel-bin/<ADD-PYTHON-EXECUTABLE-PATH-WITHOUT-.PY>.runfiles/bark_ml/python/"
    }
},
```

***

## Run a _run configuration_

* Open the run menu by clicking on the triangle in the left side bar to open the run menu (Ctrl+Shift+D)
* Select a _run configuration_
* Run the _run configuration_ by clicking on play (or hit F5)

  ![Run a run configuration](https://github.com/GAIL-4-BARK/bark-ml/blob/gail-4-bark/wiki/docs/run_a_configuration.gif)

***

## Example: A _run configuration_ for _examples/tfa.py_
```
{
    "name": "Python: examples/tfa",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}/examples/tfa.py",
    "console": "integratedTerminal",
    "env": {
        "PYTHONPATH": "${workspaceFolder}/bazel-bark-ml/bark_ml/commons/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/bark_project/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/bark_project/python/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/bark_ml/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/bark_ml/python/"
    }
},
```
The finished **.vscode/launch.json** should then look like this:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: examples/tfa",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}/examples/tfa.py",
            "console": "integratedTerminal",
            "env": {
                "PYTHONPATH": "${workspaceFolder}/bazel-bark-ml/bark_ml/commons/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/bark_project/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/bark_project/python/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/bark_ml/:${workspaceFolder}/bazel-bin/examples/tfa.runfiles/bark_ml/python/"
            }
        },
        {
            "name": ...
            ...
        }
    ]
}
```
