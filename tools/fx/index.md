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
[add-update-source](cmd/add-update-source.md) | [Software delivery](software_delivery) | register dev host as target's update source
[args](cmd/args.md) | [Build](build) | manually edit args.gn for the current build directory
[bootfs-size-report](cmd/bootfs-size-report.md) | [Run, inspect and debug](run_inspect_and_debug) | produce an uncompressed size report from a ZBI
[build](cmd/build.md) | [Build](build) | Run Ninja to build Fuchsia
[build-push](cmd/build-push.md) | [Software delivery](software_delivery) | DEPRECATED! build Fuchsia and push to device
[cipd](cmd/cipd.md) | [Source tree](source_tree) | run the cipd command line tool
[clean](cmd/clean.md) | [Build](build) | clean the current Fuchsia and Zircon build artifacts
[clean-build](cmd/clean-build.md) | [Build](build) | Clean the build directory and then perform a full build
[cleandead](cmd/cleandead.md) | [Build](build) | Delete stale generated files in the build output directory.
[cleandead-build](cmd/cleandead-build.md) | [Build](build) | Delete stale generated files and then perform a full build.
[cmc](cmd/cmc.md) | [Build](build) | Component manifest compiler
[cp](cmd/cp.md) | [Device management](device_management) | copy a file to/from a target device
[create](cmd/create.md) | [Source tree](source_tree) | Scaffold new projects
[emu](cmd/emu.md) | [Run, inspect and debug](run_inspect_and_debug) | start fuchsia in an emulator
[emu-remote](cmd/emu-remote.md) | [Other](other) | Remotely run emulator
[exec](cmd/exec.md) | [Other](other) | read the current build config, then exec
[fargo](cmd/fargo.md) | [Build](build) | Fargo is a prototype Fuchsia-specific wrapper around Cargo
[fdt](cmd/fdt.md) | [Run, inspect and debug](run_inspect_and_debug) | run fuchsia devtools
[fetch-build-artifacts](cmd/fetch-build-artifacts.md) | [Build](build) | TODO(fxbug.dev/60881): under construction.
[flash](cmd/flash.md) | [Device management](device_management) | flash and, optionally, pave a connected device
[flash-remote](cmd/flash-remote.md) | [Other](other) | Remotely build, fetch and flash
[gen](cmd/gen.md) | [Build](build) | run `gn gen` against the Fuchsia build directories.
[get-build-artifacts](cmd/get-build-artifacts.md) | [Internal api](internal_api) | DEPRECATED! Renamed to `list-build-artifacts`
[get-build-dir](cmd/get-build-dir.md) | [Build](build) | print the current fuchsia build directory
[get-device](cmd/get-device.md) | [Device discovery](device_discovery) | print the current selected device name
[get-device-addr](cmd/get-device-addr.md) | [Device discovery](device_discovery) | print the Fuchsia address of the current selected device
[get-src-dir](cmd/get-src-dir.md) | [Build](build) | print the Fuchsia source directory (checkout root, aka "//")
[gn](cmd/gn.md) | [Build](build) | meta-build system that generates build files for Ninja
[go](cmd/go.md) | [Build](build) | Manage Go source code
[goma_auth](cmd/goma_auth.md) | [Build](build) | set up authentication for the Goma distributed compilation client
[goma_ctl](cmd/goma_ctl.md) | [Build](build) | control the local Goma distributed compilation client
[helpdoc](cmd/helpdoc.md) | [Documentation](documentation) | create markdown docs for fx subcommands
[host-tool](cmd/host-tool.md) | [Run, inspect and debug](run_inspect_and_debug) | run a host tool produced by the build
[is-package-server-running](cmd/is-package-server-running.md) | [Software delivery](software_delivery) | check if the package server is running
[jiri](cmd/jiri.md) | [Source tree](source_tree) | multi-purpose tool for multi-repo development.
[jq5](cmd/jq5.md) | [Build](build) | Extends the functionality of jq to json5 objects.
[jq](cmd/jq.md) | [Other](other) | jq is a utility for manipulating JSON on the command-line.
[klog](cmd/klog.md) | [Run, inspect and debug](run_inspect_and_debug) | listen for kernel logs
[list-boards](cmd/list-boards.md) | [Build](build) | list boards available for building
[list-build-artifacts](cmd/list-build-artifacts.md) | [Internal api](internal_api) | Builds and returns a list of a desired set of build artifacts
[list-devices](cmd/list-devices.md) | [Device discovery](device_discovery) | list all nearby devices (excluding those on zedboot)
[list-packages](cmd/list-packages.md) | [Build](build) | list packages are built
[list-products](cmd/list-products.md) | [Build](build) | list products available for building
[list-usb-disks](cmd/list-usb-disks.md) | [Other](other) | list attached usb disks
[log](cmd/log.md) | [Run, inspect and debug](run_inspect_and_debug) | listen for logs from the on-device log\_listener
[mem](cmd/mem.md) | [Diagnostic](diagnostic) | invoke mem tool on target device
[merge-package-config](cmd/merge-package-config.md) | [Other](other) | 
[metrics](cmd/metrics.md) | [Other](other) | manage collection of metrics in fx tools
[mkzedboot](cmd/mkzedboot.md) | [Software delivery](software_delivery) | make a zedboot USB key
[mkzedboot-remote](cmd/mkzedboot-remote.md) | [Software delivery](software_delivery) | make a zedboot USB key
[multi](cmd/multi.md) | [Other](other) | Run an `fx` command across multiple build directories.
[netaddr](cmd/netaddr.md) | [Device discovery](device_discovery) | get the address of a running fuchsia system
[netboot](cmd/netboot.md) | [Software delivery](software_delivery) | run bootserver for netbooting
[netboot-remote](cmd/netboot-remote.md) | [Other](other) | Remotely build, fetch and netboot
[netls](cmd/netls.md) | [Device discovery](device_discovery) | list running fuchsia systems on the local network
[ninja](cmd/ninja.md) | [Build](build) | directly run the build system. Don't use for regular workflows.
[ninjatrace2json](cmd/ninjatrace2json.md) | [Build](build) | Collect Ninja trace information for analysis in chrome://tracing
[node-names](cmd/node-names.md) | [Device management](device_management) | find other names for the same node
[ota](cmd/ota.md) | [Software delivery](software_delivery) | perform a system OTA on a connected device
[pave](cmd/pave.md) | [Software delivery](software_delivery) | run bootserver for paving
[pave-remote](cmd/pave-remote.md) | [Other](other) | Remotely build, fetch and pave
[pave-zedboot](cmd/pave-zedboot.md) | [Software delivery](software_delivery) | run bootserver for paving zedboot
[pave-zedboot-remote](cmd/pave-zedboot-remote.md) | [Other](other) | Remotely build, fetch and pave zedboot
[push-package](cmd/push-package.md) | [Software delivery](software_delivery) | DEPRECATED! push packages to a device
[qemu](cmd/qemu.md) | [Run, inspect and debug](run_inspect_and_debug) | start fuchsia in qemu with a FVM disk
[reboot](cmd/reboot.md) | [Device management](device_management) | reboot a target fuchsia system
[report-bug](cmd/report-bug.md) | [Software delivery](software_delivery) | report a bug for an fx command
[repro](cmd/repro.md) | [Build](build) | Locally replicate the result of infra builds and tests
[run](cmd/run.md) | [Software delivery](software_delivery) | build Fuchsia and push to device
[run-host-tests](cmd/run-host-tests.md) | [Run, inspect and debug](run_inspect_and_debug) | DEPRECATED! build and run tests on host
[run-netboot](cmd/run-netboot.md) | [Run, inspect and debug](run_inspect_and_debug) | start fuchsia in qemu via netboot
[run-test](cmd/run-test.md) | [Run, inspect and debug](run_inspect_and_debug) | DEPRECATED! build a test package and run on target.
[run-test-component](cmd/run-test-component.md) | [Run, inspect and debug](run_inspect_and_debug) | DEPRECATED! build a test package and run on target.
[scp](cmd/scp.md) | [Device management](device_management) | invoke scp with the build ssh config
[self-build](cmd/self-build.md) | [Build](build) | build the minimal host dependencies to run fx main workflows
[self-test](cmd/self-test.md) | [Other](other) | run tests of fx and subcommands
[serial](cmd/serial.md) | [Device management](device_management) | attach to a serial console
[serve](cmd/serve.md) | [Software delivery](software_delivery) | start `pave` and `serve-updates` in a single command
[serve-remote](cmd/serve-remote.md) | [Other](other) | serve from a remote workstation
[serve-updates](cmd/serve-updates.md) | [Software delivery](software_delivery) | start the update server and attach to a running fuchsia device
[set](cmd/set.md) | [Build](build) | set up a build directory
[set-build-dir](cmd/set-build-dir.md) | [Build](build) | set the default build directory used by other fx commands
[set-device](cmd/set-device.md) | [Device discovery](device_discovery) | set the default device to interact with
[setup-macos](cmd/setup-macos.md) | [Other](other) | register host tools at MacOS Application Firewall
[setup-ufw](cmd/setup-ufw.md) | [Other](other) | setup Linux firewall rules to allow Fuchsia device and emulator traffic.
[sftp](cmd/sftp.md) | [Device management](device_management) | invoke sftp with the build ssh config
[shell](cmd/shell.md) | [Device management](device_management) | start a remote interactive shell in the target device
[ssh](cmd/ssh.md) | [Device management](device_management) | invoke ssh with the keys from $FUCHSIA\_BUILD\_DIR/ssh-keys
[status](cmd/status.md) | [Other](other) | print relevant information about the developer setup
[symbolize](cmd/symbolize.md) | [Run, inspect and debug](run_inspect_and_debug) | symbolize backtraces and program locations provided as input on stdin
[sync-to](cmd/sync-to.md) | [Source tree](source_tree) | Sync the local Fuchsia source tree to a given state
[syslog](cmd/syslog.md) | [Run, inspect and debug](run_inspect_and_debug) | DEPRECATED! [deprecated] alias for fx log
[test](cmd/test.md) | [Run, inspect and debug](run_inspect_and_debug) | Entry point for all Fuchsia tests (host, target and end-to-end)
[testgen](cmd/testgen.md) | [Test](test) | Component integration test auto-generator
[unset-device](cmd/unset-device.md) | [Device discovery](device_discovery) | unset the default device to interact with
[update](cmd/update.md) | [Software delivery](software_delivery) | DEPRECATED! [deprecated] alias for fx ota
[update-if-in-base](cmd/update-if-in-base.md) | [Software delivery](software_delivery) | check if packages are in base and update the device if needed
[use](cmd/use.md) | [Build](build) | re-use a previous build directory set up by `fx set`
[vdl](cmd/vdl.md) | [Other](other) | entry point to start/stop the Fuchsia emulator via fuchsia virtual device launcher
[vendor](cmd/vendor.md) | [Other](other) | forward commands to vendor/\*/scripts/devshell
[wait](cmd/wait.md) | [Device management](device_management) | wait for a shell to become available

## Contrib subcommands

Subcommands that have been contributed by project members that have other levels of support, ownership, or both.
The [OWNERS file](https://cs.opensource.google/fuchsia/fuchsia/+/main:tools/devshell/contrib/OWNERS) in the
contrib directory provides a pointer to the member that supports each script.

Command | Category | Description
------- | -------- | -----------
[arm-esr](cmd/arm-esr.md) | [Other](other) | decode ARM Exception Syndrome Register values
[bindc](cmd/bindc.md) | [Run, inspect and debug](run_inspect_and_debug) | run the bind program compiler and debugger
[binutils](cmd/binutils.md) | [Run, inspect and debug](run_inspect_and_debug) | Provides a shortcut to the prebuilt LLVM binutils tools
[bisect-rustc](cmd/bisect-rustc.md) | [Other](other) | 
[blobstats](cmd/blobstats.md) | [Run, inspect and debug](run_inspect_and_debug) | compute some blobfs statistics from the build
[bt-snoop-from-snapshot](cmd/bt-snoop-from-snapshot.md) | [Run, inspect and debug](run_inspect_and_debug) | extract a snoop log from a snapshot as pcap formatted data
[check-deps](cmd/check-deps.md) | [Build](build) | checks dependency graph in areas
[check-licenses](cmd/check-licenses.md) | [Documentation](documentation) | analyze the license state of a given package or directory
[clang-tidy](cmd/clang-tidy.md) | [Source tree](source_tree) | runs clang-tidy on specified files
[clippy](cmd/clippy.md) | [Other](other) | Runs a Rust helper script inside the fx environment
[clippy](cmd/clippy.md) | [Diagnostic](diagnostic) | 
[codesize](cmd/codesize.md) | [Run, inspect and debug](run_inspect_and_debug) | Code size attribution on binaries from the system image
[compdb](cmd/compdb.md) | [Build](build) | DEPRECATED
[component-graph](cmd/component-graph.md) | [Run, inspect and debug](run_inspect_and_debug) | start component graph server to map component topology
[component-surveyor](cmd/component-surveyor.md) | [Other](other) | produce a dump of v1 components in CSV form.
[core-tests](cmd/core-tests.md) | [Run, inspect and debug](run_inspect_and_debug) | run zircon core-tests
[cpu-stats](cmd/cpu-stats.md) | [Run, inspect and debug](run_inspect_and_debug) | generate a report of CPU stats from a snapshot
[dart-remote-test](cmd/dart-remote-test.md) | [Run, inspect and debug](run_inspect_and_debug) | runs a single remote test target through //scripts/run-dart-action.py
[dart-tunnel](cmd/dart-tunnel.md) | [Run, inspect and debug](run_inspect_and_debug) | forward local ports to Dart VMs on the device.
[debug](cmd/debug.md) | [Run, inspect and debug](run_inspect_and_debug) | run the debug agent on target and connect to it with zxdb
[delta](cmd/delta.md) | [Software delivery](software_delivery) | compare all built Fuchsia packages with a prior package snapshot
[dis](cmd/dis.md) | [Diagnostic](diagnostic) | Dumps disassembly for binaries from the build.
[disk-extract-serial-log](cmd/disk-extract-serial-log.md) | [Run, inspect and debug](run_inspect_and_debug) | Extract disk image from serial logs.
[exec-host-tests](cmd/exec-host-tests.md) | [Other](other) | 
[extract_pprof](cmd/extract_pprof.md) | [Run, inspect and debug](run_inspect_and_debug) | Extract pprof data from inspect.json
[extract-zbi](cmd/extract-zbi.md) | [Other](other) | 
[ffx](cmd/ffx.md) | [Other](other) | execute ffx - future fx
[fidlcat](cmd/fidlcat.md) | [Run, inspect and debug](run_inspect_and_debug) | run fidlcat on given target.
[fidldoc](cmd/fidldoc.md) | [Documentation](documentation) | generate documentation for FIDL
[fidltags](cmd/fidltags.md) | [Other](other) | generate tags for .fidl files
[flutter-attach](cmd/flutter-attach.md) | [Run, inspect and debug](run_inspect_and_debug) | attach to a running flutter module to enable hot reload and debugging
[format-code](cmd/format-code.md) | [Source tree](source_tree) | runs source formatters on modified files
[fuzz](cmd/fuzz.md) | [Run, inspect and debug](run_inspect_and_debug) | run a fuzz test on target a device
[gc](cmd/gc.md) | [Software delivery](software_delivery) | garbage collect packages on the target (reboots!)
[gce](cmd/gce.md) | [Other](other) | Google Compute Engine commands
[gdb](cmd/gdb.md) | [Run, inspect and debug](run_inspect_and_debug) | Run GDB, the GNU DeBugger.
[gen-cargo](cmd/gen-cargo.md) | [Other](other) | Runs a Rust helper script inside the fx environment
[gen-cargo](cmd/gen-cargo.md) | [Source tree](source_tree) | generate symlinks to Rust Cargo.toml output files
[gerrit-submit](cmd/gerrit-submit.md) | [Code submission and review](code_submission_and_review) | Submits chains of CLs to Gerrit
[gnu](cmd/gnu.md) | [Run, inspect and debug](run_inspect_and_debug) | Provides a shortcut to the prebuilt GNU diagnostic tools
[goma](cmd/goma.md) | [Build](build) | manage Goma distributed compilation client
[grep](cmd/grep.md) | [Source tree](source_tree) | print lines in the Fuchsia and Zircon sources matching the given pattern
[init-partition-tables](cmd/init-partition-tables.md) | [Other](other) | run bootserver for initializing partition tables
[iquery](cmd/iquery.md) | [Other](other) | 
[lint](cmd/lint.md) | [Source tree](source_tree) | runs source linters on modified files
[make-fuchsia-vol](cmd/make-fuchsia-vol.md) | [Other](other) | build a fuchsia persistent disk
[mkinstaller](cmd/mkinstaller.md) | [Software delivery](software_delivery) | make a Fuchsia installer image
[overnet](cmd/overnet.md) | [Run, inspect and debug](run_inspect_and_debug) | start an overnet host-pipe to target device
[pending-commits](cmd/pending-commits.md) | [Source tree](source_tree) | view commits not yet published to global integration
[qemu-cipd-ensure](cmd/qemu-cipd-ensure.md) | [Other](other) | Generate CIPD files to download the current QEMU package.
[regen-goldens](cmd/regen-goldens.md) | [Source tree](source_tree) | regenerates golden files in the source tree
[remove-update-source](cmd/remove-update-source.md) | [Software delivery](software_delivery) | deregisters dev host as target's update source
[roll-compiler](cmd/roll-compiler.md) | [Other](other) | 
[run-dart-action](cmd/run-dart-action.md) | [Run, inspect and debug](run_inspect_and_debug) | Run Dart actions (analysis, test, target-test)
[run-e2e-tests](cmd/run-e2e-tests.md) | [Run, inspect and debug](run_inspect_and_debug) | run e2e tests
[run-in-build](cmd/run-in-build.md) | [Run, inspect and debug](run_inspect_and_debug) | Run a command in the build directory
[run-recovery](cmd/run-recovery.md) | [Run, inspect and debug](run_inspect_and_debug) | start Fuchsia System Recovery in qemu
[run-zbi-test](cmd/run-zbi-test.md) | [Run, inspect and debug](run_inspect_and_debug) | Run a ZBI test
[run-zbi-test.py](cmd/run-zbi-test.py.md) | [Other](other) | 
[run-zbi-test-remote](cmd/run-zbi-test-remote.md) | [Run, inspect and debug](run_inspect_and_debug) | Remotely build a ZBI test, fetch and run it
[rustdoc](cmd/rustdoc.md) | [Other](other) | Runs a Rust helper script inside the fx environment
[rustdoc](cmd/rustdoc.md) | [Documentation](documentation) | generate documentation for Rust code
[rustfmt](cmd/rustfmt.md) | [Other](other) | Runs a Rust helper script inside the fx environment
[rustfmt](cmd/rustfmt.md) | [Source tree](source_tree) | format Rust code
[save-package-stats](cmd/save-package-stats.md) | [Software delivery](software_delivery) | take a snapshot of all built Fuchsia packages
[screenshot](cmd/screenshot.md) | [Device management](device_management) | takes a screenshot and copies it to the host
[scrutiny](cmd/scrutiny.md) | [Run, inspect and debug](run_inspect_and_debug) | An extensible security auditing framework and toolkit for Fuchsia.
[set-petal](cmd/set-petal.md) | [Source tree](source_tree) | configure jiri to manage a specific petal
[set-relay](cmd/set-relay.md) | [Other](other) | Actuates the state of an external relay by writing a single byte to \|tty\|.
[setup-go](cmd/setup-go.md) | [Other](other) | Set up the checkout for Go development.
[setup-usb-ethernet](cmd/setup-usb-ethernet.md) | [Other](other) | Setup udev rules for USB CDC ethernet
[show-package](cmd/show-package.md) | [Software delivery](software_delivery) | lists package contents
[smoke-test](cmd/smoke-test.md) | [Other](other) | Runs a Python helper script inside the fx environment
[smoke-test](cmd/smoke-test.md) | [Build](build) | Finds and runs tests affected by the current change.
[snapshot](cmd/snapshot.md) | [Run, inspect and debug](run_inspect_and_debug) | Obtain and parse a snapshot from a connected target.
[sniff](cmd/sniff.md) | [Run, inspect and debug](run_inspect_and_debug) | packet capture and display tool
[sniff.py](cmd/sniff.py.md) | [Other](other) | 
[symbol-index](cmd/symbol-index.md) | [Build](build) | manipulate the symbol-index file
[sync-from-stem](cmd/sync-from-stem.md) | [Source tree](source_tree) | sync integration and deps to a state matching fuchsia.git state
[test-stats](cmd/test-stats.md) | [Other](other) | Query and calculate test stats.
[test-stats.py](cmd/test-stats.py.md) | [Other](other) | Query and calculate test stats.
[traceutil](cmd/traceutil.md) | [Run, inspect and debug](run_inspect_and_debug) | Fuchsia tracing utility
[triage](cmd/triage.md) | [Run, inspect and debug](run_inspect_and_debug) | generate a report of error conditions
[unarchive-package](cmd/unarchive-package.md) | [Software delivery](software_delivery) | unarchive a Fuchsia package archive in FAR format
[update-rust-3p-outdated](cmd/update-rust-3p-outdated.md) | [Source tree](source_tree) | updates external Rust dependencies with latest from crates.io
[update-rust-3p-owners](cmd/update-rust-3p-owners.md) | [Source tree](source_tree) | updates OWNERS files for Rust third\_party dependencies
[update-rustc-third-party](cmd/update-rustc-third-party.md) | [Source tree](source_tree) | updates rustc\_library and rustc\_binary third\_party dependencies
[wipe-partition-tables](cmd/wipe-partition-tables.md) | [Other](other) | run bootserver for wiping partition tables
[zbi_json_to_d3js.py](cmd/zbi_json_to_d3js.py.md) | [Other](other) | 
[zedmon](cmd/zedmon.md) | [Other](other) | run zedmon client
[zxdb](cmd/zxdb.md) | [Run, inspect and debug](run_inspect_and_debug) | Deprecated, please use "fx debug"
