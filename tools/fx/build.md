# Build fx subcommands

Command | Description
------- | -----------
[args](cmd/args.md) | manually edit args.gn for the current build directory
[build](cmd/build.md) | Run Ninja to build Fuchsia
[clean](cmd/clean.md) | clean the current Fuchsia and Zircon build artifacts
[clean-build](cmd/clean-build.md) | clean the build directory and then perform a full build
[gen](cmd/gen.md) | run `gn gen` against the Zircon and Fuchsia build directories.
[get-build-dir](cmd/get-build-dir.md) | print the current fuchsia build directory
[gn](cmd/gn.md) | meta-build system that generates build files for Ninja
[list-boards](cmd/list-boards.md) | list boards available for building
[list-packages](cmd/list-packages.md) | list packages are built
[list-products](cmd/list-products.md) | list products available for building
[ninja](cmd/ninja.md) | directly run the build system. Don't use for regular workflows.
[ninjatrace2json](cmd/ninjatrace2json.md) | Collect Ninja trace information for analysis in chrome://tracing
[set](cmd/set.md) | set up a build directory
[set-build-dir](cmd/set-build-dir.md) | set the default build directory used by other fx commands
[use](cmd/use.md) | re-use a previous build directory set up by `fx set`
[check-deps](cmd/check-deps.md) | checks dependency graph in areas
[compdb](cmd/compdb.md) | generate a compilation database for the current build configuration
[verify-build-packages](cmd/verify-build-packages.md) | verify the structure of the build package directory in a layer
