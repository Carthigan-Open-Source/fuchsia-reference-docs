# fx - Fuchsia development commands

`fx` is the entry-point for a set of subcommands that make many tasks related to Fuchsia development easier.

It contains a large number of subcommands. Run `fx help` to see all the available subcommands.
If you use bash or zsh as a shell, source `scripts/fx-env.sh`  
to get some auto-completion.

Also see the [global options and flags](fx.md) that affect all subcommands.

# fx subcommands

## Main subcommands

Subcommands that are part of the [fx workflow](/docs/development/build/fx.md).

Command | Category | Description
------- | -------- | -----------
[add-update-source](cmd/add-update-source.md) | [Software delivery](software_delivery/README.md) | register a repository package server as a device's update source
[args](cmd/args.md) | [Build](build/README.md) | manually edit args.gn for the current build directory
[atomic-commit](cmd/atomic-commit.md) | [Other](other/README.md) | Create a pair of changes that will be submitted atomically. It will modify
[bazel](cmd/bazel.md) | [Build](build/README.md) | Run experimental Bazel build for Fuchsia platform tree
[bazel-tool](cmd/bazel-tool.md) | [Build](build/README.md) | Run the bazel-tool script in the Fuchsia Bazel workspace.
[bootfs-size-report](cmd/bootfs-size-report.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | produce an uncompressed size report from a ZBI
[build](cmd/build.md) | [Build](build/README.md) | Run Ninja to build Fuchsia
[build-and-upload](cmd/build-and-upload.md) | [Build](build/README.md) | Build and upload to GCS.
[build-metrics](cmd/build-metrics.md) | [Other](other/README.md) | manage build metrics configuration
[build-profile](cmd/build-profile.md) | [Other](other/README.md) | manage build profile configuration
[cipd](cmd/cipd.md) | [Source tree](source_tree/README.md) | run the cipd command line tool
[clean](cmd/clean.md) | [Build](build/README.md) | clean the current Fuchsia build artifacts
[clean-build](cmd/clean-build.md) | [Build](build/README.md) | Clean the build directory and then perform a full build
[cleandead](cmd/cleandead.md) | [Build](build/README.md) | Delete stale generated files in the build output directory.
[cleandead-build](cmd/cleandead-build.md) | [Build](build/README.md) | Delete stale generated files and then perform a full build.
[cleanrepo](cmd/cleanrepo.md) | [Build](build/README.md) | Remove the published repsitory in amber-files/.
[cleanrepo-build](cmd/cleanrepo-build.md) | [Build](build/README.md) | Remove the published repsitory in amber-files/ and perform a full build.
[cmc](cmd/cmc.md) | [Build](build/README.md) | Component manifest compiler
[cog-clean](cmd/cog-clean.md) | [Source](source/README.md) | Clean up the stale CartFS directories.
[cp](cmd/cp.md) | [Device management](device_management/README.md) | copy a file to/from a target device
[create-pb-zip](cmd/create-pb-zip.md) | [Other](other/README.md) | Create pb.zip suitable for flashing based on product\_bundles.json file.
[create](cmd/create.md) | [Source tree](source_tree/README.md) | Scaffold new projects
[doc-checker](cmd/doc-checker.md) | [Code submission and review](code_submission_and_review/README.md) | Check the markdown documentation using a variety of checks.
[emu](cmd/emu.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Emulate a device and interact with it (forwarded to ffx emu).
[exec](cmd/exec.md) | [Other](other/README.md) | read the current build config, then exec
[fargo](cmd/fargo.md) | [Build](build/README.md) | Fargo is a prototype Fuchsia-specific wrapper around Cargo
[fetch-build-artifacts](cmd/fetch-build-artifacts.md) | [Build](build/README.md) | TODO(https://fxbug.dev/42139110): under construction.
[flash](cmd/flash.md) | [Device management](device_management/README.md) | flash a connected device
[flash-remote](cmd/flash-remote.md) | [Other](other/README.md) | Remotely build, fetch and flash a Fuchsia image onto a device, see https://fuchsia.dev/fuchsia-src/development/sdk/ffx/flash-a-device
[format-code](cmd/format-code.md) | [Source tree](source_tree/README.md) | runs source formatters on modified files
[gen](cmd/gen.md) | [Build](build/README.md) | run `gn gen` against the Fuchsia build directories.
[get-build-artifacts](cmd/get-build-artifacts.md) | [Internal api](internal_api/README.md) | DEPRECATED! Renamed to `list-build-artifacts`
[get-build-dir](cmd/get-build-dir.md) | [Build](build/README.md) | print the current fuchsia build directory
[get-device](cmd/get-device.md) | [Device discovery](device_discovery/README.md) | print the current selected device name
[get-device-addr](cmd/get-device-addr.md) | [Device discovery](device_discovery/README.md) | print the Fuchsia address of the current selected device
[get-flash-source](cmd/get-flash-source.md) | [Internal api](internal_api/README.md) | Builds and returns a list of a desired set of build artifacts
[get-src-dir](cmd/get-src-dir.md) | [Build](build/README.md) | print the Fuchsia source directory (checkout root, aka "//")
[get-workspace-dir](cmd/get-workspace-dir.md) | [Build](build/README.md) | print the Bazel workspace directory
[gn](cmd/gn.md) | [Build](build/README.md) | meta-build system that generates build files for Ninja
[go](cmd/go.md) | [Build](build/README.md) | Manage Go source code
[helpdoc](cmd/helpdoc.md) | [Documentation](documentation/README.md) | create markdown docs for fx subcommands
[host-tool](cmd/host-tool.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | run a host tool produced by the build
[is-package-server-running](cmd/is-package-server-running.md) | [Software delivery](software_delivery/README.md) | check if the package server is running
[jiri](cmd/jiri.md) | [Source tree](source_tree/README.md) | multi-purpose tool for multi-repo development.
[jq](cmd/jq.md) | [Other](other/README.md) | jq is a utility for manipulating JSON on the command-line.
[jq5](cmd/jq5.md) | [Build](build/README.md) | Extends the functionality of jq to json5 objects.
[klog](cmd/klog.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | listen for kernel logs
[lint](cmd/lint.md) | [Source tree](source_tree/README.md) | runs static analysis checks on modified files
[list-boards](cmd/list-boards.md) | [Build](build/README.md) | list boards available for building
[list-build-artifacts](cmd/list-build-artifacts.md) | [Internal api](internal_api/README.md) | Builds and returns a list of a desired set of build artifacts
[list-devices](cmd/list-devices.md) | [Device discovery](device_discovery/README.md) | list all nearby devices (excluding those on zedboot)
[list-products](cmd/list-products.md) | [Build](build/README.md) | list products available for building
[list-usb-disks](cmd/list-usb-disks.md) | [Other](other/README.md) | list attached usb disks
[local-publish-platform](cmd/local-publish-platform.md) | [Other](other/README.md) | Release platform artifacts to local CIPD instances.
[log](cmd/log.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Display logs from a target device.
[mdlint](cmd/mdlint.md) | [Code submission and review](code_submission_and_review/README.md) | Markdown linter
[merge-package-config](cmd/merge-package-config.md) | [Other](other/README.md) | 
[metrics](cmd/metrics.md) | [Other](other/README.md) | manage collection of metrics in fx tools
[mkzedboot](cmd/mkzedboot.md) | [Software delivery](software_delivery/README.md) | make a zedboot USB key
[mkzedboot-remote](cmd/mkzedboot-remote.md) | [Software delivery](software_delivery/README.md) | make a zedboot USB key
[multi](cmd/multi.md) | [Other](other/README.md) | Run an `fx` command across multiple build directories.
[netaddr](cmd/netaddr.md) | [Device discovery](device_discovery/README.md) | get the address of a running fuchsia system
[netls](cmd/netls.md) | [Device discovery](device_discovery/README.md) | list running fuchsia systems on the local network
[ninja](cmd/ninja.md) | [Build](build/README.md) | directly run the build system. Don't use for regular workflows.
[ninjatrace2json](cmd/ninjatrace2json.md) | [Build](build/README.md) | Collect Ninja trace information for analysis in chrome://tracing
[node-names](cmd/node-names.md) | [Device management](device_management/README.md) | find other names for the same node
[ota](cmd/ota.md) | [Software delivery](software_delivery/README.md) | perform a system OTA on a connected device
[qemu](cmd/qemu.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | start fuchsia in qemu with a FVM disk
[rbe](cmd/rbe.md) | [Build](build/README.md) | check remote build configuration
[reboot](cmd/reboot.md) | [Device management](device_management/README.md) | reboot a target fuchsia system
[repro](cmd/repro.md) | [Build](build/README.md) | Locally replicate the result of infra builds and tests
[resultstore](cmd/resultstore.md) | [Build](build/README.md) | Manage build ResultStore configuration.  ResultStore is a service
[rfc](cmd/rfc.md) | [Source tree](source_tree/README.md) | Scaffold new RFCs
[run-host-tests](cmd/run-host-tests.md) | [Test](test/README.md) | DEPRECATED! build and run tests on host
[run-in-build-dir](cmd/run-in-build-dir.md) | [Build](build/README.md) | Run the given command at the root of the current build directory
[run-netboot](cmd/run-netboot.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | start fuchsia in qemu via netboot
[run-script](cmd/run-script.md) | [Other](other/README.md) | Run a custom combination of commands, able to take advantage of `fx -i` (iterative mode)
[scp](cmd/scp.md) | [Device management](device_management/README.md) | invoke scp with the build ssh config
[sdk-deps](cmd/sdk-deps.md) | [Other](other/README.md) | DEPRECATED! List the dependencies of a target, and if dependencies are in SDK
[self-build](cmd/self-build.md) | [Build](build/README.md) | build the minimal host dependencies to run fx main workflows
[self-test](cmd/self-test.md) | [Test](test/README.md) | run tests of fx and subcommands
[serial](cmd/serial.md) | [Device management](device_management/README.md) | attach to a serial console
[serve](cmd/serve.md) | [Software delivery](software_delivery/README.md) | start the update server and attach to a running fuchsia device
[serve-remote](cmd/serve-remote.md) | [Other](other/README.md) | serve from a remote workstation
[set](cmd/set.md) | [Build](build/README.md) | set up a build directory
[set-build-dir](cmd/set-build-dir.md) | [Build](build/README.md) | set the default build directory used by other fx commands
[set-device](cmd/set-device.md) | [Device discovery](device_discovery/README.md) | set the default device to interact with
[set-main-pb](cmd/set-main-pb.md) | [Build](build/README.md) | set which product bundle to build in a multi-product environment
[setup-firewall](cmd/setup-firewall.md) | [Other](other/README.md) | setup Linux firewall rules to allow Fuchsia device and emulator traffic.
[setup-ufw](cmd/setup-ufw.md) | [Other](other/README.md) | setup Linux firewall rules to allow Fuchsia device and emulator traffic.
[sftp](cmd/sftp.md) | [Device management](device_management/README.md) | invoke sftp with the build ssh config
[shell](cmd/shell.md) | [Device management](device_management/README.md) | start a remote interactive shell in the target device
[ssh](cmd/ssh.md) | [Device management](device_management/README.md) | invoke ssh with the ssh keys and configuration for Fuchsia devices.
[status](cmd/status.md) | [Other](other/README.md) | print relevant information about the developer setup
[sync-to](cmd/sync-to.md) | [Source tree](source_tree/README.md) | Sync the local Fuchsia source tree to a given state
[syslog](cmd/syslog.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | DEPRECATED! deprecated alias for fx log
[test](cmd/test.md) | [Test](test/README.md) | Entry point for all Fuchsia tests (host, target, and end-to-end)
[testgen](cmd/testgen.md) | [Test](test/README.md) | Component integration test auto-generator
[unset-device](cmd/unset-device.md) | [Device discovery](device_discovery/README.md) | unset the default device to interact with
[update](cmd/update.md) | [Software delivery](software_delivery/README.md) | DEPRECATED! deprecated alias for fx ota
[update-if-in-base](cmd/update-if-in-base.md) | [Software delivery](software_delivery/README.md) | check if packages are in base and update the device if needed
[use](cmd/use.md) | [Build](build/README.md) | re-use a previous build directory set up by `fx set`
[vendor](cmd/vendor.md) | [Other](other/README.md) | forward commands to vendor/\*/scripts/devshell
[wait](cmd/wait.md) | [Device management](device_management/README.md) | wait for a shell to become available
[worktree](cmd/worktree.md) | [Source tree](source_tree/README.md) | Manage Fuchsia worktrees

## Contrib subcommands

Subcommands that have been contributed by project members that have other levels of support, ownership, or both.
The [OWNERS file](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/contrib/OWNERS) in the
contrib directory provides a pointer to the member that supports each script.

Command | Category | Description
------- | -------- | -----------
[add-host-test](cmd/add-host-test.md) | [Build](build/README.md) | add a GN label to args.gn and regen
[add-test](cmd/add-test.md) | [Build](build/README.md) | add a GN label to args.gn and regen
[agents](cmd/agents.md) | [Developer tools](developer_tools/README.md) | Manage AI coding agent configuration, permissions, and developer workflows.
[arm-esr](cmd/arm-esr.md) | [Other](other/README.md) | decode ARM Exception Syndrome Register values
[bazel2gn](cmd/bazel2gn.md) | [Source tree](source_tree/README.md) | Syncs BUILD.gn and BUILD.bazel for targets that are dual-building in both.
[bindc](cmd/bindc.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | run the bind program compiler and debugger
[binutils](cmd/binutils.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Provides a shortcut to the prebuilt LLVM binutils tools
[bisect-rustc](cmd/bisect-rustc.md) | [Other](other/README.md) | 
[blobstats](cmd/blobstats.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | compute some blobfs statistics from the build
[bt-snoop-from-snapshot](cmd/bt-snoop-from-snapshot.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | extract a snoop log from a snapshot as pcap formatted data
[build-main-pb](cmd/build-main-pb.md) | [Build](build/README.md) | build the current default product bundle
[build-zbi](cmd/build-zbi.md) | [Kernel](kernel/README.md) | Publish a product zbi to be flashed to a device for development.
[check-deps](cmd/check-deps.md) | [Build](build/README.md) | checks dependency graph in areas
[check-goldens](cmd/check-goldens.md) | [Source tree](source_tree/README.md) | Checks all golden file comparisons in the GN build graph.
[check-licenses](cmd/check-licenses.md) | [Documentation](documentation/README.md) | analyze the license state of a given package or directory
[cl](cmd/cl.md) | [Code submission and review](code_submission_and_review/README.md) | Print the gerrit review URL and attempts to open it in the user's default browser.
[clang-tidy](cmd/clang-tidy.md) | [Source tree](source_tree/README.md) | runs clang-tidy on specified files
[clippy](cmd/clippy.md) | [Other](other/README.md) | Runs a Rust helper script inside the fx environment under the lock
[clippy](cmd/clippy.md) | [Diagnostic](diagnostic/README.md) | 
[compdb](cmd/compdb.md) | [Build](build/README.md) | DEPRECATED
[core-tests](cmd/core-tests.md) | [Test](test/README.md) | run zircon core-tests
[coverage](cmd/coverage.md) | [Test](test/README.md) | Runs test and exports coverage data.
[cpu-stats](cmd/cpu-stats.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | generate a report of CPU stats from a snapshot
[crosvm](cmd/crosvm.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Run crosvm
[dis](cmd/dis.md) | [Build](build/README.md) | Disassembles a given binary in the build.
[download-baseline](cmd/download-baseline.md) | [Other](other/README.md) | Finds the most recent successful sample build for a given builder and downloads its metrics.
[download-metrics](cmd/download-metrics.md) | [Other](other/README.md) | Downloads metrics artifacts from CAS.
[download-rust-toolchain](cmd/download-rust-toolchain.md) | [Toolchain](toolchain/README.md) | Download the Rust toolchain to the latest green build from toolchain.ci
[dtsfmt](cmd/dtsfmt.md) | [Source tree](source_tree/README.md) | dtsfmt is a utility for formatting device tree source (.dts) files.
[dupefinder](cmd/dupefinder.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Report on duplicate allocations from a heap dump.
[enable-ffx-usb](cmd/enable-ffx-usb.md) | [Other](other/README.md) | Enable support for ffx's USB protocol
[exec-host-tests](cmd/exec-host-tests.md) | [Test](test/README.md) | 
[extract-metrics](cmd/extract-metrics.md) | [Other](other/README.md) | Extracts metrics from Fuchsia performance results.
[extract-pprof](cmd/extract-pprof.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Extract pprof data from inspect.json
[extract-zbi](cmd/extract-zbi.md) | [Other](other/README.md) | 
[fastboot](cmd/fastboot.md) | [Device management](device_management/README.md) | interact directly with a device's bootloader via the fastboot protocol
[fetch-toolchain](cmd/fetch-toolchain.md) | [Build](build/README.md) | Download toolchain from CAS and print instructions
[ffx](cmd/ffx.md) | [Other](other/README.md) | execute ffx - developer tools for fuchsia devices.
[fidlcat](cmd/fidlcat.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Deprecated, please use "ffx debug fidl"
[fidldoc](cmd/fidldoc.md) | [Documentation](documentation/README.md) | generate documentation for FIDL
[fidltags](cmd/fidltags.md) | [Other](other/README.md) | generate tags for .fidl files
[find-owner](cmd/find-owner.md) | [Other](other/README.md) | 
[flash-kola](cmd/flash-kola.md) | [Other](other/README.md) | Flash Fuchsia onto a Kola board that has an unmodified bootloader.
[force-ota-from-devhost](cmd/force-ota-from-devhost.md) | [Software delivery](software_delivery/README.md) | force an Over The Air system update from devhost (reboots!)
[fuzz](cmd/fuzz.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | DEPRECATED! run a fuzz test on target a device
[gc](cmd/gc.md) | [Software delivery](software_delivery/README.md) | garbage collect packages on the target (reboots!)
[gce](cmd/gce.md) | [Other](other/README.md) | Google Compute Engine commands
[gdb](cmd/gdb.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Run GDB, the GNU DeBugger.
[gen-cargo](cmd/gen-cargo.md) | [Other](other/README.md) | Runs a Rust helper script inside the fx environment
[gen-cargo](cmd/gen-cargo.md) | [Source tree](source_tree/README.md) | generate symlinks to Rust Cargo.toml output files
[gen-watchman-config](cmd/gen-watchman-config.md) | [Developer tools](developer_tools/README.md) |  generates a .watchmanconfig file for use with jj
[gerrit-split-cl](cmd/gerrit-split-cl.md) | [Code submission and review](code_submission_and_review/README.md) | Submits chains of CLs to Gerrit
[gerrit-submit](cmd/gerrit-submit.md) | [Code submission and review](code_submission_and_review/README.md) | Submits chains of CLs to Gerrit
[get-main-pb-path](cmd/get-main-pb-path.md) | [Build](build/README.md) | get the output path to the provided product bundle
[gnu](cmd/gnu.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Provides a shortcut to the prebuilt GNU (binutils / GCC) tools
[grep](cmd/grep.md) | [Source tree](source_tree/README.md) | print lines in the Fuchsia sources matching the given pattern
[gum](cmd/gum.md) | [Other](other/README.md) | gum is a utility for adding interactivity to scripts
[iquery](cmd/iquery.md) | [Other](other/README.md) | 
[lint](cmd/lint.md) | [Source tree](source_tree/README.md) | DEPRECATED: use `fx lint` instead
[list-owners](cmd/list-owners.md) | [Source tree](source_tree/README.md) | Finds the nearest OWNERS file corresponding to the provided path, or the
[list-packages](cmd/list-packages.md) | [Build](build/README.md) | List which packages are built.
[llvm](cmd/llvm.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Provides a shortcut to the prebuilt Clang / LLVM tools
[ls-buildid](cmd/ls-buildid.md) | [Build](build/README.md) | Find binaries among build directories, the checkout, and Google Cloud
[make-fuchsia-vol](cmd/make-fuchsia-vol.md) | [Other](other/README.md) | build a fuchsia persistent disk
[mkinstaller](cmd/mkinstaller.md) | [Software delivery](software_delivery/README.md) | make a Fuchsia installer image
[mkinstaller-remote](cmd/mkinstaller-remote.md) | [Software delivery](software_delivery/README.md) | make a Fuchsia installer image from a remote build host
[move-docs](cmd/move-docs.md) | [Documentation](documentation/README.md) | Helper tool to batch move docs from one location to another
[pending-commits](cmd/pending-commits.md) | [Source tree](source_tree/README.md) | view commits not yet published to global integration
[perf-analyze](cmd/perf-analyze.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Standalone Performance Analysis Tool
[pprof](cmd/pprof.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | pprof wrapper that gives access to local files in symbol-index
[publish](cmd/publish.md) | [Software delivery](software_delivery/README.md) | publish a set of packages
[qemu-cipd-ensure](cmd/qemu-cipd-ensure.md) | [Other](other/README.md) | Generate CIPD files to download the current QEMU package.
[readme_fuchsia](cmd/readme_fuchsia.md) | [Documentation](documentation/README.md) | parse, format, and validate README.fuchsia files
[refresh-bazel-compdb](cmd/refresh-bazel-compdb.md) | [Other](other/README.md) | 
[remove-update-source](cmd/remove-update-source.md) | [Software delivery](software_delivery/README.md) | unregister a repository package server as a device's update source
[roll-compiler](cmd/roll-compiler.md) | [Other](other/README.md) | 
[run-boot-test](cmd/run-boot-test.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Run a ZBI test
[run-boot-test.py](cmd/run-boot-test.py.md) | [Other](other/README.md) | 
[run-e2e-tests](cmd/run-e2e-tests.md) | [Test](test/README.md) | run e2e tests
[run-in-build](cmd/run-in-build.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Run a command in the build directory
[run-recovery](cmd/run-recovery.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | start Fuchsia System Recovery in qemu
[run-zbi-test-remote](cmd/run-zbi-test-remote.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Remotely build a ZBI test, fetch and run it
[rust-3p-outdated](cmd/rust-3p-outdated.md) | [Other](other/README.md) | Runs a Rust helper script inside the fx environment under the lock
[rust-3p-outdated](cmd/rust-3p-outdated.md) | [Diagnostic](diagnostic/README.md) | 
[rustdoc-link](cmd/rustdoc-link.md) | [Other](other/README.md) | Runs a Rust helper script inside the fx environment
[rustdoc-link](cmd/rustdoc-link.md) | [Documentation](documentation/README.md) | Link generated documentation for Rust code. Replaces `fx rustdoc`
[set-petal](cmd/set-petal.md) | [Source tree](source_tree/README.md) | configure jiri to manage a specific petal
[set-relay](cmd/set-relay.md) | [Other](other/README.md) | Actuates the state of an external relay by writing a single byte to \|tty\|.
[setup-go](cmd/setup-go.md) | [Other](other/README.md) | Set up the checkout for Go development.
[setup-jj](cmd/setup-jj.md) | [Developer tools](developer_tools/README.md) | sets up the jj tool (if installed) for use with Fuchsia.
[setup-usb-ethernet](cmd/setup-usb-ethernet.md) | [Other](other/README.md) | Setup udev rules for USB CDC ethernet
[show-package](cmd/show-package.md) | [Software delivery](software_delivery/README.md) | lists package contents
[shush](cmd/shush.md) | [Source tree](source_tree/README.md) | silence rust lints with allows or compiler suggested fixes
[size-check](cmd/size-check.md) | [Other](other/README.md) | Convenience wrapper for running the product size checker.
[smoke-test](cmd/smoke-test.md) | [Other](other/README.md) | Runs a Python helper script inside the fx environment
[smoke-test](cmd/smoke-test.md) | [Test](test/README.md) | Finds and runs tests affected by the current change.
[snapshot](cmd/snapshot.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Obtain and parse a snapshot from a connected target.
[sniff](cmd/sniff.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Fuchsia packet capture and display tool
[sniff.py](cmd/sniff.py.md) | [Other](other/README.md) | 
[sync-from-stem](cmd/sync-from-stem.md) | [Source tree](source_tree/README.md) | sync integration and deps to a state matching fuchsia.git state
[system-status](cmd/system-status.md) | [Device management](device_management/README.md) | Get a summary of system status
[test-category](cmd/test-category.md) | [Testing](testing/README.md) | Query and view configured test category information.
[test-stats](cmd/test-stats.md) | [Test](test/README.md) | Query and calculate test stats.
[test-stats.py](cmd/test-stats.py.md) | [Test](test/README.md) | Query and calculate test stats.
[triage](cmd/triage.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | generate a report of error conditions, with Google-specific rules.
[update-3p-owners](cmd/update-3p-owners.md) | [Source tree](source_tree/README.md) | updates OWNERS files for third\_party dependencies
[update-bazel-vendor-dir](cmd/update-bazel-vendor-dir.md) | [Build](build/README.md) | Update the Bazel vendor directory to include all necessary Bazel deps.
[update-rust-3p-outdated](cmd/update-rust-3p-outdated.md) | [Source tree](source_tree/README.md) | updates external Rust dependencies with latest from crates.io
[update-rustc-third-party](cmd/update-rustc-third-party.md) | [Source tree](source_tree/README.md) | updates rustc\_library and rustc\_binary third\_party dependencies
[zbi_json_to_d3js.py](cmd/zbi_json_to_d3js.py.md) | [Other](other/README.md) | 
[zedmon](cmd/zedmon.md) | [Other](other/README.md) | run zedmon client
[zxdb](cmd/zxdb.md) | [Run, inspect and debug](run_inspect_and_debug/README.md) | Deprecated, please use "ffx debug connect"
