# Other fx subcommands

Command | Description
------- | -----------
[atomic-commit](../cmd/atomic-commit.md) | Create a pair of changes that will be submitted atomically. It will modify
[build-metrics](../cmd/build-metrics.md) | manage build metrics configuration
[build-profile](../cmd/build-profile.md) | manage build profile configuration
[create-pb-zip](../cmd/create-pb-zip.md) | Create pb.zip suitable for flashing based on product\_bundles.json file.
[exec](../cmd/exec.md) | read the current build config, then exec
[flash-remote](../cmd/flash-remote.md) | Remotely build, fetch and flash a Fuchsia image onto a device, see https://fuchsia.dev/fuchsia-src/development/sdk/ffx/flash-a-device
[ide-query](../cmd/ide-query.md) | query the fuchsia codebase to support IDE features
[jq](../cmd/jq.md) | jq is a utility for manipulating JSON on the command-line.
[list-usb-disks](../cmd/list-usb-disks.md) | list attached usb disks
[local-publish-platform](../cmd/local-publish-platform.md) | Release platform artifacts to local CIPD instances.
[merge-package-config](../cmd/merge-package-config.md) | 
[metrics](../cmd/metrics.md) | manage collection of metrics in fx tools
[multi](../cmd/multi.md) | Run an `fx` command across multiple build directories.
[run-script](../cmd/run-script.md) | Run a custom combination of commands, able to take advantage of `fx -i` (iterative mode)
[sdk-deps](../cmd/sdk-deps.md) | DEPRECATED! List the dependencies of a target, and if dependencies are in SDK
[serve-remote](../cmd/serve-remote.md) | serve from a remote workstation
[setup-firewall](../cmd/setup-firewall.md) | setup Linux firewall rules to allow Fuchsia device and emulator traffic.
[setup-ufw](../cmd/setup-ufw.md) | setup Linux firewall rules to allow Fuchsia device and emulator traffic.
[status](../cmd/status.md) | print relevant information about the developer setup
[vendor](../cmd/vendor.md) | forward commands to vendor/\*/scripts/devshell
[arm-esr](../cmd/arm-esr.md) | decode ARM Exception Syndrome Register values
[bisect-rustc](../cmd/bisect-rustc.md) | 
[clippy](../cmd/clippy.md) | Runs a Rust helper script inside the fx environment under the lock
[download-baseline](../cmd/download-baseline.md) | Finds the most recent successful sample build for a given builder and downloads its metrics.
[download-metrics](../cmd/download-metrics.md) | Downloads metrics artifacts from CAS.
[enable-ffx-usb](../cmd/enable-ffx-usb.md) | Enable support for ffx's USB protocol
[extract-metrics](../cmd/extract-metrics.md) | Extracts metrics from Fuchsia performance results.
[extract-zbi](../cmd/extract-zbi.md) | 
[ffx](../cmd/ffx.md) | execute ffx - developer tools for fuchsia devices.
[fidltags](../cmd/fidltags.md) | generate tags for .fidl files
[find-owner](../cmd/find-owner.md) | 
[flash-kola](../cmd/flash-kola.md) | Flash Fuchsia onto a Kola board that has an unmodified bootloader.
[gce](../cmd/gce.md) | Google Compute Engine commands
[gen-cargo](../cmd/gen-cargo.md) | Runs a Rust helper script inside the fx environment
[gum](../cmd/gum.md) | gum is a utility for adding interactivity to scripts
[iquery](../cmd/iquery.md) | 
[make-fuchsia-vol](../cmd/make-fuchsia-vol.md) | build a fuchsia persistent disk
[qemu-cipd-ensure](../cmd/qemu-cipd-ensure.md) | Generate CIPD files to download the current QEMU package.
[refresh-bazel-compdb](../cmd/refresh-bazel-compdb.md) | 
[roll-compiler](../cmd/roll-compiler.md) | 
[run-boot-test.py](../cmd/run-boot-test.py.md) | 
[rust-3p-outdated](../cmd/rust-3p-outdated.md) | Runs a Rust helper script inside the fx environment under the lock
[rustdoc-link](../cmd/rustdoc-link.md) | Runs a Rust helper script inside the fx environment
[set-relay](../cmd/set-relay.md) | Actuates the state of an external relay by writing a single byte to \|tty\|.
[setup-go](../cmd/setup-go.md) | Set up the checkout for Go development.
[setup-usb-ethernet](../cmd/setup-usb-ethernet.md) | Setup udev rules for USB CDC ethernet
[size-check](../cmd/size-check.md) | Convenience wrapper for running the product size checker.
[smoke-test](../cmd/smoke-test.md) | Runs a Python helper script inside the fx environment
[sniff.py](../cmd/sniff.py.md) | 
[zbi_json_to_d3js.py](../cmd/zbi_json_to_d3js.py.md) | 
[zedmon](../cmd/zedmon.md) | run zedmon client
