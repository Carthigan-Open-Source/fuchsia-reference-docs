# fx shell

start a remote interactive shell in the target device

~~~~none
usage: fx shell [-h|--help] [--check | [<command>...]]

Opens a developer shell on the target device or executes a command via
`ffx target shell`.

Arguments:
  -h|--help    Print out this message.
  --check      Diagnose SSH keys and show relevant information about SSH keys
               and the target device and exit.
  <command>    Command and arguments to pass to the target shell.

~~~~

[shell source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/shell)
