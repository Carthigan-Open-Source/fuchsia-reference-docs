# PlatformStarnixConfig

Platform configuration options for the starnix area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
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
        <tr id="enable_android_support">
            <td><code>enable_android_support</code></td>
            <td><code>bool</code></td>
            <td></td>
            <td></td>
        </tr>
</table>
