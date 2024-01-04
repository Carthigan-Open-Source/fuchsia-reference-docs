# fx build

Run Ninja to build Fuchsia

```none
usage: fx build [options] [TARGET...] [-- NINJA_OPTIONS...]

Builds a set of targets after performing a few correctness checks for the Fuchsia build.
Ninja-specific options must be provided after a -- specifier.
Each TARGET value must be a Ninja target path.

optional arguments:
  -h, --help               Print this message. Use '-- --help' to print
                           Ninja-specific help.
  --no-checks              Disable consistency checks (for fx development only).
  --log LOGFILE            Print debug information to LOGFILE. Please attach
                           the resulting file when reporting bugs.
  --fint-params-path PATH  Path to a fint params file used by an infra
                           builder. This is useful for reproducing the exact
                           set of targets built by the infrastructure.

Run `fx build -h` to see Ninja argument details.
```

[build source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/build)
