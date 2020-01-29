# fx ota

perform a system OTA on a connected device

```none
usage: fx ota [-h|--help]

Ask the target to do an OTA. The target will use any update server available
to it to do the update. This requires the target have a update server
available to it. The 'serve' fx command is typically used to make your
development host available to the target as an update server.

Arguments:
  -h|--help    Print out this message.
```

[ota source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/ota)
