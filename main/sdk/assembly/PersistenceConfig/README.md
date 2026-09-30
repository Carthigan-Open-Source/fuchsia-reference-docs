# PersistenceConfig

Configuration options for the Persistence component.

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="stop_on_idle_timeout_millis">
            <td><code>stop_on_idle_timeout_millis</code></td>
            <td><code>int64</code></td>
            <td>Controls how long persistence will wait when it is idle before it
escrows its FIDL connections back to the component framework and exits.
By default, persistence runs indefinitely and does not escrow on idle.</td>
            <td></td>
        </tr>
        <tr id="skip_update_check">
            <td><code>skip_update_check</code></td>
            <td><code>\[bool]</code></td>
            <td>Determines whether the component waits for the update check before publishing
the previous boot's data.

This is privacy and security sensitive, rarely used, and always set to false on
user builds.</td>
            <td></td>
        </tr>
        <tr id="persistence_period_seconds">
            <td><code>persistence_period_seconds</code></td>
            <td><code>int64</code></td>
            <td>Controls the duration in between snapshots on
fuchsia.diagnostics.ArchiveAccessor.previous_boot that get recorded to disk.</td>
            <td></td>
        </tr>
        <tr id="low_battery_threshold_percent">
            <td><code>low_battery_threshold_percent</code></td>
            <td><code>uint64</code></td>
            <td>Battery percentage threshold to trigger an inspect snapshot.</td>
            <td></td>
        </tr>
        <tr id="enable_shutdown_snapshot">
            <td><code>enable_shutdown_snapshot</code></td>
            <td><code>bool</code></td>
            <td>Whether to enable collecting an inspect snapshot upon shutdown.</td>
            <td></td>
        </tr>
</table>
