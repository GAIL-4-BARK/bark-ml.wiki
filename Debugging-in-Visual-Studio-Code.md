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
* Open the run menu:
  * 