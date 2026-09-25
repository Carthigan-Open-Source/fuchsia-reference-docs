# LeScanConfig

Platform configuration for Bluetooth Low Energy scanning.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="offload_filters_enabled">
            <td><code>offload_filters_enabled</code></td>
            <td><code>bool</code></td>
            <td>Whether offloaded packet filtering is enabled for scanning; bt-host checks for firmware
support before actually using the feature. This flag only enables the feature if the
firmware also supports it.</td>
            <td></td>
        </tr>
        <tr id="batched">
            <td><code>batched</code></td>
            <td><code>bool</code></td>
            <td>Whether batched scanning is enabled; bt-host checks for firmware support before actually
using the feature. This flag only enables the feature if the firmware also supports it.</td>
            <td></td>
        </tr>
        <tr id="batch_max_read_delay_seconds">
            <td><code>batch_max_read_delay_seconds</code></td>
            <td><code>uint8</code></td>
            <td>Maximum read delay in seconds for batched scanning.</td>
            <td>3</td>
        </tr>
        <tr id="active_window">
            <td><code>active_window</code></td>
            <td><code>uint16</code></td>
            <td></td>
            <td></td>
        </tr>
        <tr id="active_interval">
            <td><code>active_interval</code></td>
            <td><code>uint16</code></td>
            <td></td>
            <td></td>
        </tr>
</table>
