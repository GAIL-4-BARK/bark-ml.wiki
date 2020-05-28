### Bazel
Bazel is based on the language _Starlark_ language. It's inspired by python 3, but differs in some cases.  
[In depth Starlark explanation](https://docs.bazel.build/versions/master/skylark/language.html)

## WORKSPACE
Defines what goes into the project from the outside world.

``` 
# Defining a name is optional, but good practice to give a unique name
workspace(name = "<your-workspace-name>")

# Loads the http_archive identifier
# http_archive is responsible to load packages from somewhere on the internet into the project
# JavaScript equivalent is _import { http_archive } from "bazel_toolkit"_
#
# @bazel_tools is the bazel built in toolkit
load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")

# Here the http_archive identifier is used to import go as an example
# _name_ specifies the identifier which we can later use in the BUILD files
# sha256 and urls is specified by the archive maintainers
http_archive(
    name = "io_bazel_rules_go",
    sha256 = "e88471aea3a3a4f19ec1310a55ba94772d087e9ce46e41ae38ecebe17935de7b",
    urls = [
        "https://storage.googleapis.com/bazel-mirror/github.com/bazelbuild/rules_go/releases/download/v0.20.3/rules_go-v0.20.3.tar.gz",
        "https://github.com/bazelbuild/rules_go/releases/download/v0.20.3/rules_go-v0.20.3.tar.gz",
    ],
)

# Bazel is non recursive for security reasons
# To load the dependencies of a archive we need to load them by hand
# The dependencies are written in the load function using a varargs syntax
# JavaScript equivalent is _import { go_register_toolchains, go_rules_dependencies } from "io_bazel_rules_go"_
# See how @io_bazel_rules_go is the same as the name in the http_archive call
load("@io_bazel_rules_go//go:deps.bzl", "go_register_toolchains", "go_rules_dependencies")

# Invoke the imported dependencies
go_rules_dependencies()

# Invoke the imported dependencies
# Adds the go compiler to the project and makes go itself accessible
# Like this the go language doesn't even have to be installed beforehand
# The project is then completely independent of your systems go installation
go_register_toolchains(
    go_version = "1.13.4",  # Defaults to latest
)


```

## BUILD
Defines what happens inside of the project