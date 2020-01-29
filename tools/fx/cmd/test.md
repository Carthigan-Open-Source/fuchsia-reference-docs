# fx test

[EXPERIMENTAL] Entry point for all Fuchsia tests (host and target)

```none
usage:
 fx test {[testName ...] --host --device}

examples:
 - Execute all tests
 fx test

- Execute the test component available at this URL
 fx test fuchsia-pkg://host.com/testName/etc

 - Execute the test whose package URL's `packageName` component matches the value
 fx test testName

 - Execute all tests at and below this path
 fx test //subtree/path

Multiple test names can be supplied in the same invocation, e.g.:
 fx test //subtree/path //another/path fuchsia-pkg://...
```

[test source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/test)
