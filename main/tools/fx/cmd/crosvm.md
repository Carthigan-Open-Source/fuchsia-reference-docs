# fx crosvm

Run crosvm

~~~~none
Usage: fx crosvm [crosvm args...]

This just invokes the prebuilt crosvm directly.  This is not a wrapper
like `fx qemu` for passing useful options to run a Fuchsia image.

For trivial cases, `fx crosvm run --initrd ZBI .../linux-*-boot-shim.bin`
may be sufficient.

For usage details, visit https://crosvm.dev/book/ or see a summary with
`fx crosvm --help` and various `fx crosvm <subcommand> --help` commands.

~~~~

[crosvm source code](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/contrib/crosvm.fx)
