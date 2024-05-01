# fx find-owner

Finds the nearest OWNERS file corresponding to the provided path, or the

```none
usage: fx find-owner src/devices/bus/drivers/pci/bus.cc
       fx find-owner src/connectivity
       fx find-owner (. is implied)

This command attempts to find the nearest OWNERS file corresponding to a
target file or directory, or current directory if not otherwise specificed.

It does not handle files that have file-specific mention in an OWNERS file
outside of file's directory.
```

[find-owner source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/contrib/find-owner)
