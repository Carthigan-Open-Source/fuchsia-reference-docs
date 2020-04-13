# fx serve-updates

start the update server and attach to a running fuchsia device

```none
usage: fx serve-updates [-v] [-l host[:port]]
  -l host:port for "pm serve" to listen on
  --no-auto-config do not configure this host as a package server on the device
  -v verbose (do not suppress `pm serve` output)
```

[serve-updates source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/serve-updates)
