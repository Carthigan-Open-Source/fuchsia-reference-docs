# fx test

Entry point for all Fuchsia tests (host, target, and end-to-end)

```none
Usage: fx test [testName ...]

This is an incomplete list of options. Run 'fx test --help' for the complete set of options.
Options:
-h, --help
    --test-filter                     Runs specific test cases in v2 suite. Can be specified multiple
                                      times to pass in multiple patterns.
                                      example: --test-filter glob1 --test-filter glob2
    --agent-output                    Force machine-readable JSON output and log isolation for AI agents.
    --no-agent-output                 Disable agent output and run in standard human-readable mode (default, unless in an agent environment).
```

[test source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/test)
