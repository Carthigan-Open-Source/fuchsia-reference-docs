# fx triage

generate a report of error conditions, with Google-specific rules.

~~~~none
usage: fx vendor google triage
Processes "fx snapshot" output looking for problems specified in a config
file. If no snapshot output is specified (no '--data') it runs a new
"fx snapshot" and uses its "inspect.json" file.

This command is a direct call through to `ffx triage`, and using that
directly is likely a bit more performant.

See "fx triage --help" for full usage information.

~~~~

[triage source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/contrib/triage)
