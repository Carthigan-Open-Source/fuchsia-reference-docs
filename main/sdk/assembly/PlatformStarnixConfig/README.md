# PlatformStarnixConfig

Platform configuration options for the starnix area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="vendor_driver_services">
            <td><code>vendor_driver_services</code></td>
            <td><code>vector</code></td>
            <td>Optional list of FIDL service capability names exposed by board/product drivers (from
`#boot-drivers`, `#base-drivers`, and `#full-drivers` on eng builds) to merge into the
`starnix-vendor-driver-services` dictionary and route to Starnix kernels.

Custom `starnix_kernel` manifests can then `use` these services via
`from: "parent/starnix-vendor-driver-services"` without modifying public `.cml` manifests.</td>
            <td></td>
        </tr>
        <tr id="socket_mark">
            <td><code>socket_mark</code></td>
            <td><code><a class='link' href="../SocketMarkTreatment">SocketMarkTreatment</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="remotevol_in_process">
            <td><code>remotevol_in_process</code></td>
            <td><code>bool</code></td>
            <td>Whether `remotevol` mounts the Fxfs volume in-process rather than over FIDL.</td>
            <td></td>
        </tr>
        <tr id="prefetch_kernel">
            <td><code>prefetch_kernel</code></td>
            <td><code>bool</code></td>
            <td>If true, starnix_kernel will do an operation to prefetch its binary into memory before
starting up. This is a strategy to mitigate execution delays from demand paging. See
https://fxbug.dev/515805843</td>
            <td></td>
        </tr>
        <tr id="network_manager">
            <td><code>network_manager</code></td>
            <td><code><a class='link' href="../NetworkManagerTreatment">NetworkManagerTreatment</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="kernel_url">
            <td><code>kernel_url</code></td>
            <td><code>\[string]</code></td>
            <td>Optional absolute `fuchsia-pkg://` component URL of the `starnix_kernel` component
launched by `starnix_runner`.

When omitted, `starnix_runner` launches its default subpackaged kernel
(`"starnix_kernel#meta/starnix_kernel.cm"`). Products can override this with a
product-provided `fuchsia-pkg://` component URL (for example, a vendor-specific
`starnix_kernel` package) without replacing `starnix_runner`.</td>
            <td></td>
        </tr>
        <tr id="enabled">
            <td><code>enabled</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="enable_wakeup_test">
            <td><code>enable_wakeup_test</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="enable_data_collection">
            <td><code>enable_data_collection</code></td>
            <td><code>bool</code></td>
            <td>Whether `starnix_runner` enables Fuchsia data collection unconditionally on `userdebug`
builds at startup. Defaults to `false` so products that sync user consent from Android
preserve persisted opt-out state across reboots.</td>
            <td></td>
        </tr>
        <tr id="enable_android_support">
            <td><code>enable_android_support</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
</table>
