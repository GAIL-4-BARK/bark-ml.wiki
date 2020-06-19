### Bazel
Bazel is based on the language _Starlark_ language. It's inspired by python3, but differs in some cases.  
[In depth Starlark explanation](https://docs.bazel.build/versions/master/skylark/language.html)

I take the information from: 
* [BazelCon 2019 Day 2: Half-Day Bazel Bootcamp (Part 1)](https://www.youtube.com/watch?v=BGOEq5FdNUQ)
* [BazelCon 2019 Day 2: Half-Day Bazel Bootcamp (Part 2)](https://www.youtube.com/watch?v=1KbfkOWO-DY)

## WORKSPACE
Defines what goes into the project from the outside world.

``` 
# Defining a name is optional, but good practice to give a unique name
workspace(name = "<your-workspace-name>")

# Loads the http_archive identifier
# http_archive is responsible to load packages from somewhere on the internet into the project
# JavaScript equivalent is import { http_archive } from "bazel_toolkit"
#
# @bazel_tools is the bazel built in toolkit
load("@bazel_tools//tools/build_defs/repo:http.bzl", "http_archive")

# Here the http_archive identifier is used to import go as an example
# name specifies the identifier which we can later use in the BUILD files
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
# JavaScript equivalent is import { go_register_toolchains, go_rules_dependencies } from "io_bazel_rules_go"
# See how io_bazel_rules_go is the same as the name in the http_archive call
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

## BUILD.bazel
Defines what happens inside of the project.

```
# Load again some packages from io_bazel_rules_go which is loaded in the WORKSPACE
load("@io_bazel_rules_go//go:def.bzl", "go_binary", "go_library")

# A library groups code into a usable container
go_library(
    name = "go_default_library",                                # Name of the library
    srcs = ["server.go"],                                       # List of files to compile
    importpath = "github.com/example/project/groceries",        # Go specific stuff
    visibility = ["//visibility:private"],                      # Visibility of the library inside of the Bazel build system
    deps = ["@com_github_mattn_go_slim//:go_default_library"],  # Dependency of the library to the go std lib
)

# A binary is something that can be explicitly run
go_binary(
    name = "groceries",                    # Name of the binary 
    embed = [":go_default_library"],       # Import the go_default_library, the : says that it resides in the same module folder
    visibility = ["//visibility:public"],  # Visibility of the binary inside of the Bazel build system
)

# ------------------ Unrelated to previous, but nice to see ------------------------------
load("@rules_java//java:defs.bzl", "java_binary", "java_library", "java_test")

package(default_visibility = ["//visibility:public"])

# An alias defines an command identifier that can be then used to execute what is specified in actual
# alias can only be defined in BUILD.bazel, not in WORKSPACE
# 
# In this case the jdk identifier will later pick the correct jkd_ target based on the platform
# no_match_error is printed if your platform does not match any of the select options
alias(
    name = "jdk",
    actual = select(
        {
            "@bazel_tools//src/conditions:darwin": "@jdk8_macos//:jdk",
            "@bazel_tools//src/conditions:darwin_x86_64": "@jdk8_macos//:jdk",
            "@bazel_tools//src/conditions:linux_x86_64": "@jdk8_linux//:jdk",
            "@bazel_tools//src/conditions:windows": "@jdk8_windows//:jdk",
        },
        no_match_error = "Could not find a JDK for host execution environment, please explicitly" +
                         " provide one using `--host_javabase.`",
    ),
)
```

# Actually building
Build from where the WORKSPACE file is located.
```
# Build everything that can be build
bazel build '...'
```

```
# Build the binary groceries inside the groceries directory
bazel build //groceries:groceries
```

```
# Equal to the line above; You can omit the binary name if it is the same as the package name
bazel build //groceries
```

***

## Testing
```
bazel test <name-of-tests> --test_verbose_timeout_warnings --test_output=all

# For example
bazel test //bark_ml/tests/py_library_tf2rl_tests:generate_expert_trajectories_tests --test_verbose_timeout_warnings --test_output=all
bazel test //bark_ml/tests/py_library_tf2rl_tests:load_expert_trajectories_tests --test_verbose_timeout_warnings --test_output=all

bazel test :unit_tests --test_verbose_timeout_warnings --test_output=all
```

## Directory creation in runtime in normal and in test mode

- You can not specify dependency paths in a BUILD file, if the path does not exist already.
- If you run bazel in test mode with sandbox, you can not create folders.
- If you run bazel in test mode without sandbox, you can create folders.
- If you run bazel in normal mode, with or without sandbox, you can create folders.

So, to conclude:
- build targets, which ARE NOT meant to be run in test mode, can be written in the BUILD files normally, every kind of dir making will be ok.
- build targets, which ARE meant to be run in test mode, should be not be run in a sandbox, because then it can not create dirs. (Which is needed, since a timestamped dir is always created by tf2rl for logging)
- In every case it is enough to specify the root dir under which every other dirs (expert_data, logs, models, params) can be found. (And where possibly some other dirs are going to be created in runtime.)