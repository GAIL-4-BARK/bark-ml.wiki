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
* Open the run menu by clicking on the triangle in the left side bar to open the run menu (Ctrl+Shift+D):

  ![Click on the triangle in the left side bar to open the run menu (Ctrl+Shift+D)](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/create_launch_json_highlighted.png)

* Create a new **launch.json** file for the run configurations by clicking on **create a launch.json file**:

  ![Create a new launch.json file for the run configurations by clicking on create a launch.json file](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/create_launch_json_create_a_launch_json_file.png)`

* Select **Python file** for the type of debug configuration:

  ![Select Python file for the type of debug configuration](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/select_debug_configuration.png)

***

## Add a run configuration for a python file
The following template is inserted into the **.vscode/launch.json** file. If there exists no **.vscode/launch.json** file see the previous section.  

To create a new _run configuration_ for a python file that you want to debug, copy the following template into the _configurations_ section of the **launch.json** file:
```
{
    "name": "Python: <THE-NAME-OF-YOUR-CONFIGURATION>",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}/<PATH-TO-THE-PYTHON-FILE-THAT-YOU-WANT-TO-DEBUG-ENDING-ON-.PY>",
    "console": "integratedTerminal",
    "env": 
        {
            "PYTHONPATH": "${workspaceFolder}/bazel-bin/<PATH-TO-THE-PYTHON-FILE-THAT-YOU-WANT-TO-DEBUG-WITHOUT-.PY>.runfiles/bark_project/python/:${workspaceFolder}/bazel-bin/<PATH-TO-THE-PYTHON-FILE-THAT-YOU-WANT-TO-DEBUG-WITHOUT-.PY>.runfiles/bark_project:${workspaceFolder}/bazel-bin/<PATH-TO-THE-PYTHON-FILE-THAT-YOU-WANT-TO-DEBUG-WITHOUT-.PY>.runfiles/bark_ml"
        }
},
```

***

## Run a _run configuration_
* Open the run menu by clicking on the triangle in the left side bar to open the run menu (Ctrl+Shift+D)

  ![Open the run menu by clicking on the triangle in the left side bar to open the run menu (Ctrl+Shift+D)](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/run_a_configuration_open_run_menu.png)

* Select a _run configuration_:

  ![Open the selection dropdown](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/run_a_configuration_open_selection_dropdown.png)

  ![Select a run configuration](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/select_run_configuration.png)

* Run the _run configuration_ (Or hit F5):

  ![Run the run configuration](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/run_a_configuration_run_selected_configuration.png)

***

## Example: A _run configuration_ for _configurations/highway/configuration.py_
```
{
    "name": "Python: Highway Configuration",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}/configurations/highway/configuration.py",
    "console": "integratedTerminal",
    "env": 
        {
            "PYTHONPATH": "${workspaceFolder}/bazel-bin/configurations/highway/configuration.runfiles/bark_project/python/:${workspaceFolder}/bazel-bin/configurations/highway/configuration.runfiles/bark_project:${workspaceFolder}/bazel-bin/configurations/highway/configuration.runfiles/bark_ml"
        }
},
```
The finished **.vscode/launch.json** should then look like this:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Highway Configuration",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}/configurations/highway/configuration.py",
            "console": "integratedTerminal",
            "env": 
                {
                    "PYTHONPATH": "${workspaceFolder}/bazel-bin/configurations/highway/configuration.runfiles/bark_project/python/:${workspaceFolder}/bazel-bin/configurations/highway/configuration.runfiles/bark_project:${workspaceFolder}/bazel-bin/configurations/highway/configuration.runfiles/bark_ml"
                }
        },
        {
            "name": ...
            ...
        }
    ]
}
```

