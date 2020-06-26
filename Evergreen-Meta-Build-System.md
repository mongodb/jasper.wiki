# Evergreen Meta-Build System
[Evergreen](https://github.com/evergreen-ci/evergreen) is a continuous integration system used at MongoDB. While it
doesn't actually relate to process management, the meta-build system builds on top of Jasper's process management
functionality to provide a companion utility to integrate projects into Evergreen.

Basically, if you don't care about Evergreen or its project configuration, ignore this page entirely.

# Auto-Generation of Configuration
<!-- TODO: link CLI wiki docs once they exist -->
The meta-build system provides functionality that helps simple projects to easily create Evergreen project
configurations. In order to create project configurations, you will need:
* The Jasper CLI
* Jasper build files

In order to create the Evergreen configuration, you will have to do the following:
1. Create the [Jasper build file(s)](#jasper-build-files).
2. Pass the build file(s) to the Jasper CLI to create the Evergreen configuration.

The supported build/testing frameworks are:
* Go
* Make

## Jasper Build Files
Jasper build files are intermediate YAML files used to generate Evergreen configurations. You can write the build files
in two different ways:
1. With a _generator file_: a single YAML file containing all the build configuration information.
2. With a _control file_: a single YAML file containing references to multiple other YAML files, each of which have a
   part of the build configuration information.

---

## Go Configurations
Go projects support running tests in tasks. Each task generated in the Evergreen configuration corresponds to a package
defined in the build file(s).

Go also supports [automatic package discovery](#automatic-package-discovery) so that you do not need to explicitly
define all the packages that need to be tested.

---

### Generator File
#### Top-Level Configuration
| Key                   | Required | Type            | Description                                                                                                                                                                                                                     |
|-----------------------|----------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| root_package          | Y        | String          | The name of the project's top-level package (e.g. for Jasper, it's `github.com/mongodb/jasper`).                                                                                                                                |
| packages              | Y        | List            | Explicitly define Go packages. Can be automatically populated using [package discovery](#automatic-package-discovery).                                                                                                          |
| variants              | Y        | List            | Define variants that should run tests and which packages should be tested.                                                                                                                                                      |
| env                   | Y        | Map             | Define environment variables that will apply to all task. `GOROOT` and `GOPATH` are required. `GOPATH` should be a path relative to [the working directory used in the CLI](#generating-evergreen-configurations-with-the-cli). |
| discover_source_files | N        | Bool            | Discover packages containing only source files when discovering packages. By default, this is false.                                                                                                                            |
| default_tags          | N        | List of Strings | Define tags that apply to all packages by default (unless explicitly excluded by a package with exclude_tags).                                                                                                                  |

##### Example
```yaml
root_package: github.com/owner/repo
packages:
    - name: test-root
      path: .
variants:
    - name: ubuntu
      distros: ["ubuntu1804-small", "ubuntu1804-large"]
      packages:
        - name: test-root
env:
    GOPATH: /path/to/gopath
    GOROOT: /path/to/goroot
```

#### Variant Definition
| Key      | Required | Type            | Description                                                                                                                  |
|----------|----------|-----------------|------------------------------------------------------------------------------------------------------------------------------|
| name     | Y        | String          | The variant name.                                                                                                            |
| distros  | Y        | List of Strings | The distros this variant can run on.                                                                                         |
| packages | Y        | List            | References to packages to run on this variant by name, path, or tag.                                                         |
| env      | N        | Map             | Define environment variables for this variant. This has higher precedence than the global and package environment variables. |
| flags    | N        | List of Strings | Additional flags to pass to the underlying go binary.                                                                        |

##### Example
```yaml
variants:
    - name: ubuntu
      distros: ["ubuntu1804-small", "ubuntu1804-large"]
      packages:
        - tag: coverage
    - name: arch
      distros: ["archlinux-small"]
      packages:
        - name: test-util
        - path: .
      flags: ["-cover"]
```

#### Package Definition
| Key          | Required | Type            | Description                                                                                                                                                                                                      |
|--------------|----------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| path         | Y        | String          | The path to the package to test, relative to the root package. The root package can be referenced using a dot (".").                                                                                             |
| name         | N        | String          | An alias for the package.                                                                                                                                                                                        |
| tags         | N        | List of Strings | Define tags for the package.                                                                                                                                                                                     |
| exclude_tags | N        | List of Strings | Top-level default tags that should not be applied to the package.                                                                                                                                                |
| env          | N        | Map             | Define environment variables for this package. `GOPATH` cannot be redefined for a package. This has higher precedence that global environment variables but lower precedence than variant environment variables. |
| flags        | N        | List of Strings | Additional flags to pass to the underlying go binary.                                                                                                                                                            |

##### Example
```yaml
packages:
    - name: test-util
      path: ./util
      tags: ["race-detector", "test"]
      flags: ["-race"]
    - path: .
      tags: ["test"]
      flags: ["-timeout=20m"]
      env:
        GOROOT: /path/to/GOROOT
```

---

### Control File
| Key      | Required | Type            | Description                                                                                       |
|----------|----------|-----------------|---------------------------------------------------------------------------------------------------|
| general  | Y        | String          | The path to the file containing the top-level configuration. Supports gitignore-style globbing.   |
| variants | Y        | List of Strings | The path(s) to the file(s) containing the variant definitions. Supports gitignore-style globbing. |
| packages | Y        | List of Strings | The path(s) to the file(s) containing the package definitions. Supports gitignore-style globbing. |

#### Example


#### General File
| Key                   | Required | Type            | Description                                                                                                                                                                                                                       |
|-----------------------|----------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| root_package          | Y        | String          | The name of the project's top-level package (e.g. for Jasper, it's `github.com/mongodb/jasper`).                                                                                                                                  |
| env                   | Y        | Map             | Define environment variables that will apply to all task. `GOROOT` and `GOPATH` are required. `GOPATH` should be a path relative to [the working directory used in the CLI](#generating-evergreen-configurations-with-the-cli). |
| discover_source_files | N        | Bool            | Discover packages containing only source files when discovering packages. By default, this is false.                                                                                                                              |
| default_tags          | N        | List of Strings | Define tags that apply to all packages by default (unless explicitly excluded by a package with exclude_tags).                                                                                                                    |

#### Variants File
See [variant definition](#variant-definition).

#### Package File
See [package definition](#package-definition).

---

### Automatic Package Discovery
When you [use the CLI](#cli-usage) to generate your Evergreen configuration, package can be automatically defined so
that you do not have to define every single package that you wish to test. Any package within the root package that
contains a Go test file (i.e. `*_test.go`) will be defined if there is not already an explicit definition for that
package in the build file. That way, you can reference packages within your variants without needing to write
boilerplate definitions. Automatically discovered packages are equivalent to package definitions that have only the path
specified.

It is also possible to create package definitions for packages containing only Go source files and no tests (i.e.
`*.go`). This can be achieved with the discover_source_files option in the [top-level configuration](#top-level-configuration).

#### Example
The root directory is laid out as follows:
```txt
.
├── util
├── foo
│   ├── bar
│   │   └── bar.go
│   ├── bat
│   │   ├── foo.go
│   │   └── foo_test.go
│   ├── foo.go
│   └── foo_test.go
├── util.go
└── util_test.go
```
Assuming there are no packages explicitly defined, package discovery will create the following definitions:
```yaml
packages:
    - path: .
    - path: util
    - path: foo
    - path: foo/bat
```
foo/bar will not be defined as a package since it does not contain Go test files.

---

### Generating Evergreen Configurations with the CLI
The Jasper CLI is used to generate Evergreen configurations once you have the build files. You must give it either a
generator file or a control file and it will write the resulting Evergreen configuration to stdout.

| Flag           | Required | Type   | Description                                                                    |
|----------------|----------|--------|--------------------------------------------------------------------------------|
| working_dir    | Y        | String | The directory containing the `GOPATH` directory.                               |
| output_file    | N        | String | The file where the configuration should be written.                            |
| generator_file | N        | String | The path to the generator file. Either this or control_file must be specified. |
| control_file   | N        | String | The path to the control file. Either this or generator_file must be specified. |

#### Quick Usage
Create an Evergreen configuration from a [generator file](#generator-file):
```sh
jasper generate golang --working_dir <path_to_directory_containing_gopath> --generator_file <path_to_generator_file>
```
Alternatively, if you use a [control file](#control-file), use the following command:
```sh
jasper generate golang --working_dir <path_to_directory_containing_gopath> --control_file <path_to_generator_file>
```