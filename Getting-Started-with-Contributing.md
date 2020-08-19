All of the building/testing/linting is done using a Makefile.

# Testing
Run tests for a single package:
```sh
make test-<package_path>
```
where `package_path` is the dash-separated path to the package. For example, if you want to test the options package,
you would run:
```sh
make test-options
```
If you want to test the executor package located at `internal/executor`, you would run:
```sh
make test-internal-executor
```
A special case is the root package, which is called jasper. To test the root package, you would run:
```sh
make test-jasper
```

Run all tests:
```sh
make test
```

## Options
Options to control how the tests execute use environment variables, which can be prepended to the `make` command.

### RUN_TEST
Filter the name of the tests you want to run according to a pattern.

This is the same as the go test [`-run` flag](https://golang.org/pkg/testing/#hdr-Subtests_and_Sub_benchmarks).

Example:
```sh
RUN_TEST=TestProcessImplementations make test-jasper
```

### RUN_COUNT
Run the tests the specified number of times. This can be especially useful if you want to force a test whose result has
been cached to re-run. For example, if you do not make a code change in between test runs, it will returned the cached
result.

This is the same as the go test `-count` flag (documentation is in `go help testflag`).

Example:
```sh
RUN_COUNT=10 make test-options
```

### DISABLE_COVERAGE
Disable code coverage analysis.

Example:
```sh
DISABLE_COVERAGE=1 make test-jasper
```

### RACE_DETECTOR
Enable the [race detector](https://golang.org/doc/articles/race_detector.html).

This is the same as the go test `-race` flag.

Example:
```sh
RACE_DETECTOR=1 make test-jasper
```

### SKIP_LONG
Skip all tests that have been [marked as long tests](https://golang.org/pkg/testing/#hdr-Skipping).

This is the same as the go test `-short` flag (documentation is in `go help testflag`).

Example:
```sh
SKIP_LONG=1 make test-jasper
```

# Linting
Linting follows the same syntax as [testing](#testing), except that it is prefixed with `lint-` instead of `test-`. For
example, to lint the root package, you would run:
```sh
make lint-jasper
```

All linting is done using [`golangci-lint`](https://github.com/golangci/golangci-lint).

# Benchmarking
Run the benchmarks:
```sh
make benchmarks
```

# Building
Check compilation:
```sh
make compile
```

Build the Jasper CLI:
```sh
make cli
```

If you want to build for a different platform, you can specify environment variables. For example, to build for Linux
AMD64:
```sh
GOOS=linux GOARCH=amd64 make cli
```
