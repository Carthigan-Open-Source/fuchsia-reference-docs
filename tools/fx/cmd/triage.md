# fx triage

generate a report of error conditions

```none
usage: fx triage [--config <config-file>]
                 [--inspect <path-to-inspect.json>]

Processes "fx bugreport" output looking for problems specified in a config
file. If no bugreport output is specified (no '--inspect') it runs a new
"fx bugreport" and uses its "inspect.json" file.

   --config <config-file-or-dir>      Path to config file or dir
   --inspect <path-to-inspect.json>   Path to inspect.json
   --output_format <format>           How the results should be formatted.
   --test                             Run self-tests (only)

0 or more --config paths may be given. Path is relative to CWD, or absolute.
  If path is a directory, path/*.triage will be loaded.
  If 0 paths are given, config defaults to
  /src/diagnostics/config/triage/*.triage.

0 or 1 --inspect paths may be given. Path is relative to CWD, or absolute.
  If no path is given, `fx bugreport` will be run using a temp directory.

1 --output_format type can be given. Currently only text and csv are supported.
  Text is the default option.
```

[triage source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/contrib/triage)
