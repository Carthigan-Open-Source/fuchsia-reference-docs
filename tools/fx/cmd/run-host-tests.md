# fx run-host-tests

build and run tests on host

```none
Usage: fx run-host-tests [-z] [host test names ...] [-- [test runner flags]]
Builds and runs the given host tests.
With "-z" passed, only Zircon tests will be run - and
without it only tests from Garnet and above.
Test runner flags can typically be --gtest_filter=TestSuiteName.TestName
to restrict to a particular test or set of tests.
```

[run-host-tests source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/run-host-tests)
