# AudioDeviceRegistryConfig

Configuration options for AudioDeviceRegistry.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ignore_devices">
            <td><code>ignore_devices</code></td>
            <td><code>bool</code></td>
            <td>Do not detect/acquire audio devices; allow others to directly connect to audio drivers.</td>
            <td></td>
        </tr>
        <tr id="eager_start">
            <td><code>eager_start</code></td>
            <td><code>bool</code></td>
            <td>Start the ADR during target boot-up, rather than upon first client connection.</td>
            <td></td>
        </tr>
</table>
