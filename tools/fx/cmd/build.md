# fx build

Run Ninja to build Fuchsia

```none
usage: fx build [--log FILENAME] [-SWITCH...] | TARGET ...]

This runs Ninja after performing a few sanity checks for the Fuchsia build.

optional arguments:
  --log LOGFILE     Print debug information to LOGFILE. Please attach the
                    resulting file when reporting bugs.

Other arguments are passed through to Ninja.
Run `fx build -h` to see Ninja argument details.
```

[build source code](https://cs.opensource.google/fuchsia/fuchsia/+/master:tools/devshell/build)
