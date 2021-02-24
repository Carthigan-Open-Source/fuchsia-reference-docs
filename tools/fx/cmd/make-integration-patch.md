# fx make-integration-patch

Creates an integration CL to test other CLs in the global integration commit queue.

```none
usage: fx make-integration-patch

The command prints instructions and prompts the user for input. Once
all input has been collected, it creates a patches.json file in
integration/, creates a changelist and pushes it to Gerrit.
```

[make-integration-patch source code](https://cs.opensource.google/fuchsia/fuchsia/+/master:tools/devshell/contrib/make-integration-patch)
