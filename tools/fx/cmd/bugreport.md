# fx bugreport

Obtain and parse a bugreport from a connected target.

```none
Connects to a running target and obtains a bugreport that contains useful
information for debugging a target.

Information supplied includes:
- Build information and annotations.
- Kernel and System logs.
- Inspect Data.

If no directory is supplied, a unique one will be generated.

Usage: fx bugreport [(--output-directory|-o)] <DIRECTORY>] -- <TARGET ARGS>

   --output-directory    (Optional) Directory where the files will be stored.
                         Must be an existing directory.

   <TARGET ARGS>         Arguments to be passed to the bugreport client within
                         the target.
```

[bugreport source code](https://fuchsia.googlesource.com/fuchsia/+/master/tools/devshell/contrib/bugreport)
