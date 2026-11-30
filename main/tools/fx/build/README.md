# Build fx subcommands

Command | Description
------- | -----------
[args](../cmd/args.md) | manually edit args.gn for the current build directory
[bazel](../cmd/bazel.md) | Run experimental Bazel build for Fuchsia platform tree
[bazel-tool](../cmd/bazel-tool.md) | Run the bazel-tool script in the Fuchsia Bazel workspace.
[build](../cmd/build.md) | Run Ninja to build Fuchsia
[build-and-upload](../cmd/build-and-upload.md) | Build and upload to GCS.
[build-forkserver](../cmd/build-forkserver.md) | turn the Python build forkserver on or off
[clean](../cmd/clean.md) | clean the current Fuchsia build artifacts
[clean-build](../cmd/clean-build.md) | Clean the build directory and then perform a full build
[cleandead](../cmd/cleandead.md) | Delete stale generated files in the build output directory.
[cleandead-build](../cmd/cleandead-build.md) | Delete stale generated files and then perform a full build.
[cleanrepo](../cmd/cleanrepo.md) | Remove the published repsitory in amber-files/.
[cleanrepo-build](../cmd/cleanrepo-build.md) | Remove the published repsitory in amber-files/ and perform a full build.
[cmc](../cmd/cmc.md) | Component manifest compiler
[fargo](../cmd/fargo.md) | Fargo is a prototype Fuchsia-specific wrapper around Cargo
[fetch-build-artifacts](../cmd/fetch-build-artifacts.md) | TODO(https://fxbug.dev/42139110): under construction.
[gen](../cmd/gen.md) | run `gn gen` against the Fuchsia build directories.
[get-build-dir](../cmd/get-build-dir.md) | print the current fuchsia build directory
[get-src-dir](../cmd/get-src-dir.md) | print the Fuchsia source directory (checkout root, aka "//")
[get-workspace-dir](../cmd/get-workspace-dir.md) | print the Bazel workspace directory
[gn](../cmd/gn.md) | meta-build system that generates build files for Ninja
[go](../cmd/go.md) | Manage Go source code
[jq5](../cmd/jq5.md) | Extends the functionality of jq to json5 objects.
[list-boards](../cmd/list-boards.md) | list boards available for building
[list-products](../cmd/list-products.md) | list products available for building
[ninja](../cmd/ninja.md) | directly run the build system. Don't use for regular workflows.
[ninjatrace2json](../cmd/ninjatrace2json.md) | Collect Ninja trace information for analysis in chrome://tracing
[rbe](../cmd/rbe.md) | check remote build configuration
[repro](../cmd/repro.md) | Locally replicate the result of infra builds and tests
[resultstore](../cmd/resultstore.md) | Manage build ResultStore configuration.  ResultStore is a service
[run-in-build-dir](../cmd/run-in-build-dir.md) | Run the given command at the root of the current build directory
[self-build](../cmd/self-build.md) | build the minimal host dependencies to run fx main workflows
[set](../cmd/set.md) | set up a build directory
[set-build-dir](../cmd/set-build-dir.md) | set the default build directory used by other fx commands
[set-main-pb](../cmd/set-main-pb.md) | set which product bundle to build in a multi-product environment
[use](../cmd/use.md) | re-use a previous build directory set up by `fx set`
[add-host-test](../cmd/add-host-test.md) | add a GN label to args.gn and regen
[add-test](../cmd/add-test.md) | add a GN label to args.gn and regen
[build-main-pb](../cmd/build-main-pb.md) | build the current default product bundle
[check-deps](../cmd/check-deps.md) | checks dependency graph in areas
[compdb](../cmd/compdb.md) | DEPRECATED
[dis](../cmd/dis.md) | Disassembles a given binary in the build.
[fetch-toolchain](../cmd/fetch-toolchain.md) | Download toolchain from CAS and print instructions
[get-main-pb-path](../cmd/get-main-pb-path.md) | get the output path to the provided product bundle
[list-packages](../cmd/list-packages.md) | List which packages are built.
[ls-buildid](../cmd/ls-buildid.md) | Find binaries among build directories, the checkout, and Google Cloud
[update-bazel-vendor-dir](../cmd/update-bazel-vendor-dir.md) | Update the Bazel vendor directory to include all necessary Bazel deps.
