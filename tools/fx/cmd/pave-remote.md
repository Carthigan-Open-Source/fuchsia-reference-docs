# fx pave-remote

Remotely build, fetch and pave

```none
usage: fx pave-remote HOST [DIR] [--no-pave] [--no-build]

Connect to HOST, run a build using fx from DIR, fetch the artifacts and
start the paver.

 --no-build    do not build, just pull artifacts already present
 --no-pave     do not start the paver, just pull the artifacts

 HOST          the hostname to connect to
 DIR           defaults to ~/fuchsia, the path to the FUCHSIA_DIR on HOST
```

[pave-remote source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/pave-remote)
