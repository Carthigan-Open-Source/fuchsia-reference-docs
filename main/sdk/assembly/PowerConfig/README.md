# PowerConfig

Platform configuration options for the starnix area.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="testing_sag_enabled">
            <td><code>testing_sag_enabled</code></td>
            <td><code>bool</code></td>
            <td>Whether the testing SAG with testing based controls should be used. This will only work when |suspend_enabled| is also true, as there is no SAG when suspend support is disabled. TODO(https://fxbug.dev/335526423): Remove when no longer needed.</td>
            <td></td>
        </tr>
        <tr id="suspend_enabled">
            <td><code>suspend_enabled</code></td>
            <td><code>bool</code></td>
            <td>Whether power suspend/resume is supported.</td>
            <td></td>
        </tr>
        <tr id="storage_power_management_enabled">
            <td><code>storage_power_management_enabled</code></td>
            <td><code>bool</code></td>
            <td>Whether storage power management is supported. This will only work on |suspend_enabled| is also true. TODO(https://fxbug.dev/383772372): Remove when no longer needed.</td>
            <td>true</td>
        </tr>
        <tr id="metrics_logging_config">
            <td><code>metrics_logging_config</code></td>
            <td><code>Option<Utf8PathBuf></code></td>
            <td>Configuration of devices and drivers for power-metrics collection</td>
            <td></td>
        </tr>
        <tr id="enable_non_hermetic_testing">
            <td><code>enable_non_hermetic_testing</code></td>
            <td><code>bool</code></td>
            <td>Whether to include the power framework components that are needed for power system non-hermetic testing in the platform.</td>
            <td></td>
        </tr>
</table>
