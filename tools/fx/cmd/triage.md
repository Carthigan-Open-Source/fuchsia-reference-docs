# fx triage

generate a report of error conditions

```none
usage: fx triage [--config <config-file>]
                 [--bugreport <path-to-bugreport>]
Processes "fx bugreport" output looking for problems specified in a config
file. If no bugreport output is specified (no '--inspect') it runs a new
"fx bugreport" and uses its "inspect.json" file.

   --config <config-file-or-dir>      Path to config file or dir
   --bugreport <dir>                  Directory to get an inspect.json file from
   --inspect <file>                   Path to inspect.json
   --tag <tag>                        Adds an action tag to include
   --exclude-tag <tag>                Adds an action tag to exclude
   --test                             (deprecated) Run self-tests (only)

0 or more --config paths may be given. Path is relative to CWD, or absolute.
  If path is a directory, path/*.triage will be loaded.
  If 0 paths are given, config defaults to
  /src/diagnostics/config/triage/*.triage.

0 or more --tag values may be given. If tags are provided, only actions with
  matching tags will be included.

0 or more --exclude-tag values may be given. If exclude tags are provided,
  actions with matching tags will be excluded. This value is ignored if
  any --tag values are included.

If no --tag values or --exclude-tag values are included then all of the
  actions will be included.

0 or more --bugreport or --inspect paths may be given. 
  --bugreport is path to a directory containing an unpacked "bugreport.zip".
  For this path, 'fx triage' will analyze all supported filetypes.
  Currently, the only supported filetype is inspect.json.
  Future versions will add support for different files.
  --inspect is a path to an Inspect tree output dump file (e.g. "inspect.json" from bugreport).
  If no --bugreport and no --inspect is given,
  --bugreport with the result of `fx bugreport` will be invoked and analyzed.
```

[triage source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/contrib/triage)
