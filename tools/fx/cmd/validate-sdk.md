# fx validate-sdk

Attempt to build a few known SDK-based OOT repos based on a core SDK

```none

This command attempts to build some known SDK-based OOT repos with an SDK
produced with the local Fuchsia tree and build configuration.

Usage: fx validate-sdk [[REPO/CLNUM/PATCHSET] ...]

It first runs the equivalent of 'fx build sdk:core sdk:driver'

Then for each SDK-based repo from the list:
                sdk-samples/getting-started
                sdk-samples/drivers
                fortune-teller
   it will clone the corresponding repo and attempt to build it with
the local SDK produced by 'fx build sdk:core sdk:driver'

Given that some of these repos, like getting-started and drivers, only
update their SDK every few weeks, there will likely be a WIP roller CL
that you may want to patch before attempting to build.
If you want to patch a CL from these repos before validating the SDK,
you can use the [REPO/CL/PATCHSET] syntax:

      Examples:
         fx validate-sdk
         fx validate-sdk drivers/715716/9 getting-started/691515/11

```

[validate-sdk source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/contrib/validate-sdk)
