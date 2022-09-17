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
[add-update-source](cmd/add-update-source.md) | [Software delivery](software_delivery.md) | register dev host as target's update source
[args](cmd/args.md) | [Build](build.md) | manually edit args.gn for the current build directory
[bazel](cmd/bazel.md) | [Build](build.md) | Run experimental Bazel build for Fuchsia platform tree
[bootfs-size-report](cmd/bootfs-size-report.md) | [Run, inspect and debug](run_inspect_and_debug.md) | produce an uncompressed size report from a ZBI
[build](cmd/build.md) | [Build](build.md) | Run Ninja to build Fuchsia
[build-metrics](cmd/build-metrics.md) | [Other](other.md) | manage build metrics configuration
[build-push](cmd/build-push.md) | [Software delivery](software_delivery.md) | DEPRECATED! build Fuchsia and push to device
[check-goldens](cmd/check-goldens.md) | [Source tree](source_tree.md) | Checks all golden file comparisons in the GN build graph.
[cipd](cmd/cipd.md) | [Source tree](source_tree.md) | run the cipd command line tool
[clean](cmd/clean.md) | [Build](build.md) | clean the current Fuchsia build artifacts
[clean-build](cmd/clean-build.md) | [Build](build.md) | Clean the build directory and then perform a full build
[cleandead](cmd/cleandead.md) | [Build](build.md) | Delete stale generated files in the build output directory.
[cleandead-build](cmd/cleandead-build.md) | [Build](build.md) | Delete stale generated files and then perform a full build.
[cmc](cmd/cmc.md) | [Build](build.md) | Component manifest compiler
[cp](cmd/cp.md) | [Device management](device_management.md) | copy a file to/from a target device
[create](cmd/create.md) | [Source tree](source_tree.md) | Scaffold new projects
[emu](cmd/emu.md) | [Run, inspect and debug](run_inspect_and_debug.md) | start fuchsia in an emulator
[emu-remote](cmd/emu-remote.md) | [Other](other.md) | Remotely run emulator
[exec](cmd/exec.md) | [Other](other.md) | read the current build config, then exec
[fargo](cmd/fargo.md) | [Build](build.md) | Fargo is a prototype Fuchsia-specific wrapper around Cargo
[fetch-build-artifacts](cmd/fetch-build-artifacts.md) | [Build](build.md) | TODO(fxbug.dev/60881): under construction.
[flash](cmd/flash.md) | [Device management](device_management.md) | flash and, optionally, pave a connected device
[flash-remote](cmd/flash-remote.md) | [Other](other.md) | Remotely build, fetch and flash
[gen](cmd/gen.md) | [Build](build.md) | run `gn gen` against the Fuchsia build directories.
[get-build-artifacts](cmd/get-build-artifacts.md) | [Internal api](internal_api.md) | DEPRECATED! Renamed to `list-build-artifacts`
[get-build-dir](cmd/get-build-dir.md) | [Build](build.md) | print the current fuchsia build directory
[get-device](cmd/get-device.md) | [Device discovery](device_discovery.md) | print the current selected device name
[get-device-addr](cmd/get-device-addr.md) | [Device discovery](device_discovery.md) | print the Fuchsia address of the current selected device
[get-src-dir](cmd/get-src-dir.md) | [Build](build.md) | print the Fuchsia source directory (checkout root, aka "//")
[gn](cmd/gn.md) | [Build](build.md) | meta-build system that generates build files for Ninja
[go](cmd/go.md) | [Build](build.md) | Manage Go source code
[goma_auth](cmd/goma_auth.md) | [Build](build.md) | set up authentication for the Goma distributed compilation client
[goma_ctl](cmd/goma_ctl.md) | [Build](build.md) | control the local Goma distributed compilation client
[helpdoc](cmd/helpdoc.md) | [Documentation](documentation.md) | create markdown docs for fx subcommands
[host-tool](cmd/host-tool.md) | [Run, inspect and debug](run_inspect_and_debug.md) | run a host tool produced by the build
[is-package-server-running](cmd/is-package-server-running.md) | [Software delivery](software_delivery.md) | check if the package server is running
[jiri](cmd/jiri.md) | [Source tree](source_tree.md) | multi-purpose tool for multi-repo development.
[jq](cmd/jq.md) | [Other](other.md) | jq is a utility for manipulating JSON on the command-line.
[jq5](cmd/jq5.md) | [Build](build.md) | Extends the functionality of jq to json5 objects.
[klog](cmd/klog.md) | [Run, inspect and debug](run_inspect_and_debug.md) | listen for kernel logs
[list-boards](cmd/list-boards.md) | [Build](build.md) | list boards available for building
[list-build-artifacts](cmd/list-build-artifacts.md) | [Internal api](internal_api.md) | Builds and returns a list of a desired set of build artifacts
[list-devices](cmd/list-devices.md) | [Device discovery](device_discovery.md) | list all nearby devices (excluding those on zedboot)
[list-packages](cmd/list-packages.md) | [Build](build.md) | list packages are built
[list-products](cmd/list-products.md) | [Build](build.md) | list products available for building
[list-usb-disks](cmd/list-usb-disks.md) | [Other](other.md) | list attached usb disks
[log](cmd/log.md) | [Run, inspect and debug](run_inspect_and_debug.md) | listen for logs from the on-device log\_listener
[mem](cmd/mem.md) | [Diagnostic](diagnostic.md) | invoke mem tool on target device
[merge-package-config](cmd/merge-package-config.md) | [Other](other.md) | 
[metrics](cmd/metrics.md) | [Other](other.md) | manage collection of metrics in fx tools
[mkzedboot](cmd/mkzedboot.md) | [Software delivery](software_delivery.md) | make a zedboot USB key
[mkzedboot-remote](cmd/mkzedboot-remote.md) | [Software delivery](software_delivery.md) | make a zedboot USB key
[multi](cmd/multi.md) | [Other](other.md) | Run an `fx` command across multiple build directories.
[netaddr](cmd/netaddr.md) | [Device discovery](device_discovery.md) | get the address of a running fuchsia system
[netboot](cmd/netboot.md) | [Software delivery](software_delivery.md) | run bootserver for netbooting
[netboot-remote](cmd/netboot-remote.md) | [Other](other.md) | Remotely build, fetch and netboot
[netls](cmd/netls.md) | [Device discovery](device_discovery.md) | list running fuchsia systems on the local network
[ninja](cmd/ninja.md) | [Build](build.md) | directly run the build system. Don't use for regular workflows.
[ninjatrace2json](cmd/ninjatrace2json.md) | [Build](build.md) | Collect Ninja trace information for analysis in chrome://tracing
[node-names](cmd/node-names.md) | [Device management](device_management.md) | find other names for the same node
[ota](cmd/ota.md) | [Software delivery](software_delivery.md) | perform a system OTA on a connected device
[pave](cmd/pave.md) | [Software delivery](software_delivery.md) | run bootserver for paving
[pave-remote](cmd/pave-remote.md) | [Other](other.md) | Remotely build, fetch and pave
[pave-zedboot](cmd/pave-zedboot.md) | [Software delivery](software_delivery.md) | run bootserver for paving zedboot
[pave-zedboot-remote](cmd/pave-zedboot-remote.md) | [Other](other.md) | Remotely build, fetch and pave zedboot
[push-package](cmd/push-package.md) | [Software delivery](software_delivery.md) | DEPRECATED! push packages to a device
[qemu](cmd/qemu.md) | [Run, inspect and debug](run_inspect_and_debug.md) | start fuchsia in qemu with a FVM disk
[reboot](cmd/reboot.md) | [Device management](device_management.md) | reboot a target fuchsia system
[report-bug](cmd/report-bug.md) | [Software delivery](software_delivery.md) | report a bug for an fx command
[repro](cmd/repro.md) | [Build](build.md) | Locally replicate the result of infra builds and tests
[rfc](cmd/rfc.md) | [Source tree](source_tree.md) | Scaffold new RFCs
[run](cmd/run.md) | [Software delivery](software_delivery.md) | build Fuchsia and push to device
[run-host-tests](cmd/run-host-tests.md) | [Test](test.md) | DEPRECATED! build and run tests on host
[run-in-build-dir](cmd/run-in-build-dir.md) | [Build](build.md) | Run the given command at the root of the current build directory
[run-netboot](cmd/run-netboot.md) | [Run, inspect and debug](run_inspect_and_debug.md) | start fuchsia in qemu via netboot
[run-test](cmd/run-test.md) | [Test](test.md) | DEPRECATED! build a test package and run on target.
[run-test-component](cmd/run-test-component.md) | [Test](test.md) | DEPRECATED! build a test package and run on target.
[scp](cmd/scp.md) | [Device management](device_management.md) | invoke scp with the build ssh config
[self-build](cmd/self-build.md) | [Build](build.md) | build the minimal host dependencies to run fx main workflows
[self-test](cmd/self-test.md) | [Test](test.md) | run tests of fx and subcommands
[serial](cmd/serial.md) | [Device management](device_management.md) | attach to a serial console
[serve](cmd/serve.md) | [Software delivery](software_delivery.md) | start `pave` and `serve-updates` in a single command
[serve-remote](cmd/serve-remote.md) | [Other](other.md) | serve from a remote workstation
[serve-updates](cmd/serve-updates.md) | [Software delivery](software_delivery.md) | start the update server and attach to a running fuchsia device
[set](cmd/set.md) | [Build](build.md) | set up a build directory
[set-build-dir](cmd/set-build-dir.md) | [Build](build.md) | set the default build directory used by other fx commands
[set-device](cmd/set-device.md) | [Device discovery](device_discovery.md) | set the default device to interact with
[setup-macos](cmd/setup-macos.md) | [Other](other.md) | register host tools at MacOS Application Firewall
[setup-ufw](cmd/setup-ufw.md) | [Other](other.md) | setup Linux firewall rules to allow Fuchsia device and emulator traffic.
[sftp](cmd/sftp.md) | [Device management](device_management.md) | invoke sftp with the build ssh config
[shell](cmd/shell.md) | [Device management](device_management.md) | start a remote interactive shell in the target device
[ssh](cmd/ssh.md) | [Device management](device_management.md) | invoke ssh with the keys from $FUCHSIA\_BUILD\_DIR/ssh-keys
[status](cmd/status.md) | [Other](other.md) | print relevant information about the developer setup
[symbolize](cmd/symbolize.md) | [Run, inspect and debug](run_inspect_and_debug.md) | symbolize backtraces and program locations provided as input on stdin
[sync-to](cmd/sync-to.md) | [Source tree](source_tree.md) | Sync the local Fuchsia source tree to a given state
[syslog](cmd/syslog.md) | [Run, inspect and debug](run_inspect_and_debug.md) | DEPRECATED! [deprecated] alias for fx log
[test](cmd/test.md) | [Test](test.md) | Entry point for all Fuchsia tests (host, target and end-to-end)
[testgen](cmd/testgen.md) | [Test](test.md) | Component integration test auto-generator
[unset-device](cmd/unset-device.md) | [Device discovery](device_discovery.md) | unset the default device to interact with
[update](cmd/update.md) | [Software delivery](software_delivery.md) | DEPRECATED! [deprecated] alias for fx ota
[update-if-in-base](cmd/update-if-in-base.md) | [Software delivery](software_delivery.md) | check if packages are in base and update the device if needed
[use](cmd/use.md) | [Build](build.md) | re-use a previous build directory set up by `fx set`
[vdl](cmd/vdl.md) | [Other](other.md) | entry point to start/stop the Fuchsia emulator via fuchsia virtual device launcher
[vendor](cmd/vendor.md) | [Other](other.md) | forward commands to vendor/\*/scripts/devshell
[wait](cmd/wait.md) | [Device management](device_management.md) | wait for a shell to become available

## Contrib subcommands

Subcommands that have been contributed by project members that have other levels of support, ownership, or both.
The [OWNERS file](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/contrib/OWNERS) in the
contrib directory provides a pointer to the member that supports each script.

Command | Category | Description
------- | -------- | -----------
[arm-esr](cmd/arm-esr.md) | [Other](other.md) | decode ARM Exception Syndrome Register values
[bindc](cmd/bindc.md) | [Run, inspect and debug](run_inspect_and_debug.md) | run the bind program compiler and debugger
[binutils](cmd/binutils.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Provides a shortcut to the prebuilt LLVM binutils tools
[bisect-rustc](cmd/bisect-rustc.md) | [Other](other.md) | 
[blobstats](cmd/blobstats.md) | [Run, inspect and debug](run_inspect_and_debug.md) | compute some blobfs statistics from the build
[bt-snoop-from-snapshot](cmd/bt-snoop-from-snapshot.md) | [Run, inspect and debug](run_inspect_and_debug.md) | extract a snoop log from a snapshot as pcap formatted data
[check-deps](cmd/check-deps.md) | [Build](build.md) | checks dependency graph in areas
[check-licenses](cmd/check-licenses.md) | [Documentation](documentation.md) | analyze the license state of a given package or directory
[clang-tidy](cmd/clang-tidy.md) | [Source tree](source_tree.md) | runs clang-tidy on specified files
[clippy](cmd/clippy.md) | [Other](other.md) | Runs a Rust helper script inside the fx environment
[clippy](cmd/clippy.md) | [Diagnostic](diagnostic.md) | 
[compdb](cmd/compdb.md) | [Build](build.md) | DEPRECATED
[component-graph](cmd/component-graph.md) | [Run, inspect and debug](run_inspect_and_debug.md) | start component graph server to map component topology
[component-surveyor](cmd/component-surveyor.md) | [Other](other.md) | produce a dump of v1 components in CSV form.
[core-tests](cmd/core-tests.md) | [Test](test.md) | run zircon core-tests
[coverage](cmd/coverage.md) | [Test](test.md) | Runs test and exports coverage data.
[cpu-stats](cmd/cpu-stats.md) | [Run, inspect and debug](run_inspect_and_debug.md) | generate a report of CPU stats from a snapshot
[dart-remote-test](cmd/dart-remote-test.md) | [Test](test.md) | runs a single remote test target through //scripts/run-dart-action.py
[dis](cmd/dis.md) | [Diagnostic](diagnostic.md) | Dumps disassembly for binaries from the build.
[disk-extract-serial-log](cmd/disk-extract-serial-log.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Extract disk image from serial logs.
[exec-host-tests](cmd/exec-host-tests.md) | [Test](test.md) | 
[extract-pprof](cmd/extract-pprof.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Extract pprof data from inspect.json
[extract-zbi](cmd/extract-zbi.md) | [Other](other.md) | 
[ffx](cmd/ffx.md) | [Other](other.md) | execute ffx - future fx
[fidlcat](cmd/fidlcat.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Deprecated, please use "ffx debug fidl"
[fidldoc](cmd/fidldoc.md) | [Documentation](documentation.md) | generate documentation for FIDL
[fidltags](cmd/fidltags.md) | [Other](other.md) | generate tags for .fidl files
[force-ota-from-devhost](cmd/force-ota-from-devhost.md) | [Software delivery](software_delivery.md) | force an Over The Air system update from devhost (reboots!)
[format-code](cmd/format-code.md) | [Source tree](source_tree.md) | runs source formatters on modified files
[fuzz](cmd/fuzz.md) | [Run, inspect and debug](run_inspect_and_debug.md) | run a fuzz test on target a device
[gc](cmd/gc.md) | [Software delivery](software_delivery.md) | garbage collect packages on the target (reboots!)
[gce](cmd/gce.md) | [Other](other.md) | Google Compute Engine commands
[gdb](cmd/gdb.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Run GDB, the GNU DeBugger.
[gen-cargo](cmd/gen-cargo.md) | [Other](other.md) | Runs a Rust helper script inside the fx environment
[gen-cargo](cmd/gen-cargo.md) | [Source tree](source_tree.md) | generate symlinks to Rust Cargo.toml output files
[gerrit-split-cl](cmd/gerrit-split-cl.md) | [Code submission and review](code_submission_and_review.md) | Submits chains of CLs to Gerrit
[gerrit-submit](cmd/gerrit-submit.md) | [Code submission and review](code_submission_and_review.md) | Submits chains of CLs to Gerrit
[gnu](cmd/gnu.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Provides a shortcut to the prebuilt GNU diagnostic tools
[goma](cmd/goma.md) | [Build](build.md) | manage Goma distributed compilation client
[grep](cmd/grep.md) | [Source tree](source_tree.md) | print lines in the Fuchsia sources matching the given pattern
[init-partition-tables](cmd/init-partition-tables.md) | [Other](other.md) | run bootserver for initializing partition tables
[iquery](cmd/iquery.md) | [Other](other.md) | 
[lint](cmd/lint.md) | [Source tree](source_tree.md) | runs source linters on modified files
[make-fuchsia-vol](cmd/make-fuchsia-vol.md) | [Other](other.md) | build a fuchsia persistent disk
[mkinstaller](cmd/mkinstaller.md) | [Software delivery](software_delivery.md) | make a Fuchsia installer image
[move-docs](cmd/move-docs.md) | [Documentation](documentation.md) | Helper tool to batch move docs from one location to another
[overnet](cmd/overnet.md) | [Run, inspect and debug](run_inspect_and_debug.md) | start an overnet host-pipe to target device
[pending-commits](cmd/pending-commits.md) | [Source tree](source_tree.md) | view commits not yet published to global integration
[qemu-cipd-ensure](cmd/qemu-cipd-ensure.md) | [Other](other.md) | Generate CIPD files to download the current QEMU package.
[regen-goldens](cmd/regen-goldens.md) | [Source tree](source_tree.md) | regenerates golden files in the source tree
[remove-update-source](cmd/remove-update-source.md) | [Software delivery](software_delivery.md) | deregisters dev host as target's update source
[roll-compiler](cmd/roll-compiler.md) | [Other](other.md) | 
[run-dart-action](cmd/run-dart-action.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Run Dart actions (analysis, test, target-test)
[run-e2e-tests](cmd/run-e2e-tests.md) | [Test](test.md) | run e2e tests
[run-in-build](cmd/run-in-build.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Run a command in the build directory
[run-recovery](cmd/run-recovery.md) | [Run, inspect and debug](run_inspect_and_debug.md) | start Fuchsia System Recovery in qemu
[run-zbi-test](cmd/run-zbi-test.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Run a ZBI test
[run-zbi-test-remote](cmd/run-zbi-test-remote.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Remotely build a ZBI test, fetch and run it
[run-zbi-test.py](cmd/run-zbi-test.py.md) | [Other](other.md) | 
[rustdoc](cmd/rustdoc.md) | [Other](other.md) | Runs a Rust helper script inside the fx environment
[rustdoc](cmd/rustdoc.md) | [Documentation](documentation.md) | generate documentation for Rust code
[rustfmt](cmd/rustfmt.md) | [Other](other.md) | Runs a Rust helper script inside the fx environment
[rustfmt](cmd/rustfmt.md) | [Source tree](source_tree.md) | format Rust code
[scrutiny](cmd/scrutiny.md) | [Run, inspect and debug](run_inspect_and_debug.md) | An extensible security auditing framework and toolkit for Fuchsia.
[set-petal](cmd/set-petal.md) | [Source tree](source_tree.md) | configure jiri to manage a specific petal
[set-relay](cmd/set-relay.md) | [Other](other.md) | Actuates the state of an external relay by writing a single byte to \|tty\|.
[setup-go](cmd/setup-go.md) | [Other](other.md) | Set up the checkout for Go development.
[setup-usb-ethernet](cmd/setup-usb-ethernet.md) | [Other](other.md) | Setup udev rules for USB CDC ethernet
[show-package](cmd/show-package.md) | [Software delivery](software_delivery.md) | lists package contents
[shush](cmd/shush.md) | [Source tree](source_tree.md) | silence rust lints with allows or compiler suggested fixes
[size-check](cmd/size-check.md) | [Other](other.md) | Convenience wrapper for running the product size checker.
[smoke-test](cmd/smoke-test.md) | [Other](other.md) | Runs a Python helper script inside the fx environment
[smoke-test](cmd/smoke-test.md) | [Test](test.md) | Finds and runs tests affected by the current change.
[snapshot](cmd/snapshot.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Obtain and parse a snapshot from a connected target.
[sniff](cmd/sniff.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Fuchsia packet capture and display tool
[sniff.py](cmd/sniff.py.md) | [Other](other.md) | 
[symbol-index](cmd/symbol-index.md) | [Build](build.md) | manipulate the symbol-index file
[sync-from-stem](cmd/sync-from-stem.md) | [Source tree](source_tree.md) | sync integration and deps to a state matching fuchsia.git state
[test-stats](cmd/test-stats.md) | [Test](test.md) | Query and calculate test stats.
[test-stats.py](cmd/test-stats.py.md) | [Test](test.md) | Query and calculate test stats.
[traceutil](cmd/traceutil.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Fuchsia tracing utility
[triage](cmd/triage.md) | [Run, inspect and debug](run_inspect_and_debug.md) | generate a report of error conditions
[unarchive-package](cmd/unarchive-package.md) | [Software delivery](software_delivery.md) | unarchive a Fuchsia package archive in FAR format
[update-rust-3p-outdated](cmd/update-rust-3p-outdated.md) | [Source tree](source_tree.md) | updates external Rust dependencies with latest from crates.io
[update-rust-3p-owners](cmd/update-rust-3p-owners.md) | [Source tree](source_tree.md) | updates OWNERS files for Rust third\_party dependencies
[update-rustc-third-party](cmd/update-rustc-third-party.md) | [Source tree](source_tree.md) | updates rustc\_library and rustc\_binary third\_party dependencies
[validate-sdk](cmd/validate-sdk.md) | [Build](build.md) | Attempt to build a few known SDK-based OOT repos based on a core SDK
[wipe-partition-tables](cmd/wipe-partition-tables.md) | [Other](other.md) | run bootserver for wiping partition tables
[zbi_json_to_d3js.py](cmd/zbi_json_to_d3js.py.md) | [Other](other.md) | 
[zedmon](cmd/zedmon.md) | [Other](other.md) | run zedmon client
[zxdb](cmd/zxdb.md) | [Run, inspect and debug](run_inspect_and_debug.md) | Deprecated, please use "ffx debug connect"
