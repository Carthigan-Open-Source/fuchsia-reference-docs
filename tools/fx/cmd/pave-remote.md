# fx pave-remote

Remotely build, fetch and pave

```none
usage: fx pave-remote HOST [DIR] [--no-pave] [--no-build]
         [--no-check-ssh-keys] [-- PAVE_ARGS]

Connect to HOST, run a build using fx from DIR, fetch the artifacts and
start the paver.

 --no-build           do not build, just pull artifacts already present
 --no-pave            do not start the paver, just pull the artifacts
 --no-check-ssh-keys  do not verify that the default SSH credentials are the
                      same before paving.
 --                   pass any arguments after the -- to the fx pave command

 HOST          the hostname to connect to
 DIR           defaults to ~/fuchsia, the path to the FUCHSIA_DIR on HOST
 PAVE_ARGS     arguments for the fx pave command

HOST and DIR are persisted in the file //.fx-remote-config and are reused as
defaults in future invocations of any 'fx *-remote' tools.
```

[pave-remote source code](https://cs.opensource.google/fuchsia/fuchsia/+/master:tools/devshell/pave-remote)
