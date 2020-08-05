# fx emu-remote

Remotely run emulator

```none
usage: fx emu-remote [--no-emu] [--no-turn] [--no-open] [--display DPY]
[--port PORT] HOST [DIR] [-- ARGS]

Connect to HOST, run a build using fx from DIR, start the emulator,
and open WebRTC connection using local browser.

 --no-emu      only tunnel, do not start emulator
 --no-turn     do not use turn configuration
 --no-open     do not open https://web-femu.appspot.com, just run emulator
 --display DPY do not start virtual display, use DPY instead
 --port PORT   port used on local machine to connect with emulator over HTTP (default: 8080).

 HOST          the hostname to connect to
 DIR           defaults to ~/fuchsia, the path to the FUCHSIA_DIR on HOST
 ARGS          arguments to pass to emulator

HOST and DIR are persisted in the file //.fx-remote-config and are reused as
defaults in future invocations of any 'fx *-remote' tools.
```

[emu-remote source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/emu-remote)
