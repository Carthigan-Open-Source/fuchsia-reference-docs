# Run, inspect and debug fx subcommands

Command | Description
------- | -----------
[bootfs-size-report](../cmd/bootfs-size-report.md) | produce an uncompressed size report from a ZBI
[debug](../cmd/debug.md) | Starts target-side zxdb debug sessions
[emu](../cmd/emu.md) | Emulate a device and interact with it (forwarded to ffx emu).
[host-tool](../cmd/host-tool.md) | run a host tool produced by the build
[klog](../cmd/klog.md) | listen for kernel logs
[log](../cmd/log.md) | Display logs from a target device.
[qemu](../cmd/qemu.md) | start fuchsia in qemu with a FVM disk
[run-netboot](../cmd/run-netboot.md) | start fuchsia in qemu via netboot
[syslog](../cmd/syslog.md) | DEPRECATED! deprecated alias for fx log
[bindc](../cmd/bindc.md) | run the bind program compiler and debugger
[binutils](../cmd/binutils.md) | Provides a shortcut to the prebuilt LLVM binutils tools
[blobstats](../cmd/blobstats.md) | compute some blobfs statistics from the build
[bt-snoop-from-snapshot](../cmd/bt-snoop-from-snapshot.md) | extract a snoop log from a snapshot as pcap formatted data
[cpu-stats](../cmd/cpu-stats.md) | generate a report of CPU stats from a snapshot
[crosvm](../cmd/crosvm.md) | Run crosvm
[dupefinder](../cmd/dupefinder.md) | Report on duplicate allocations from a heap dump.
[extract-pprof](../cmd/extract-pprof.md) | Extract pprof data from inspect.json
[fidlcat](../cmd/fidlcat.md) | Deprecated, please use "ffx debug fidl"
[fuzz](../cmd/fuzz.md) | DEPRECATED! run a fuzz test on target a device
[gdb](../cmd/gdb.md) | Run GDB, the GNU DeBugger.
[gnu](../cmd/gnu.md) | Provides a shortcut to the prebuilt GNU (binutils / GCC) tools
[llvm](../cmd/llvm.md) | Provides a shortcut to the prebuilt Clang / LLVM tools
[perf-analyze](../cmd/perf-analyze.md) | Standalone Performance Analysis Tool
[pprof](../cmd/pprof.md) | pprof wrapper that gives access to local files in symbol-index
[run-boot-test](../cmd/run-boot-test.md) | Run a ZBI test
[run-in-build](../cmd/run-in-build.md) | Run a command in the build directory
[run-recovery](../cmd/run-recovery.md) | start Fuchsia System Recovery in qemu
[run-zbi-test-remote](../cmd/run-zbi-test-remote.md) | Remotely build a ZBI test, fetch and run it
[snapshot](../cmd/snapshot.md) | Obtain and parse a snapshot from a connected target.
[sniff](../cmd/sniff.md) | Fuchsia packet capture and display tool
[triage](../cmd/triage.md) | generate a report of error conditions, with Google-specific rules.
[zxdb](../cmd/zxdb.md) | Deprecated, please use "ffx debug connect"
