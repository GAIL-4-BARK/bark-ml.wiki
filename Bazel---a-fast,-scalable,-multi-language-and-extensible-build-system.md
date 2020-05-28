### Bazel
Bazel is based on the language _Starlark_ language. It's inspired by python 3, but differs in some cases.  
[In depth Starlark explanation](https://docs.bazel.build/versions/master/skylark/language.html)

## WORKSPACE
Defines what goes into the project from the outside world.

``` 
# Defining a name is optional, but good practice to give a unique name
workspace(name = "<your-workspace-name>")

load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")

```

## BUILD
Defines what happens inside of the project