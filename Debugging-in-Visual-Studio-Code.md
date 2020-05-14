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

## Setup a specific run configuration 
* Open the run menu by clicking on the triangle in the left side bar to open the run menu (Ctrl+Shift+D):

  ![Click on the triangle in the left side bar to open the run menu (Ctrl+Shift+D)](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/create_launch_json_highlighted.png)

* Create a new _launch.json_ file for the run configurations by clicking on _create a launch.json file_:

  ![Create a new launch.json file for the run configurations by clicking on create a launch.json file](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/create_launch_json_create_a_launch_json_file.png)`

* Select _Python file_ for the type of debug configuration:

  ![Select Python file for the type of debug configuration](https://github.com/GAIL-4-BARK/bark-ml/blob/debug_in_vs_code_wiki/docs/select_debug_configuration.png)